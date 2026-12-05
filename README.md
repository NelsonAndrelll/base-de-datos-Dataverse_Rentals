IF DB_ID('DataverseRentals_Spring') IS NULL
    CREATE DATABASE DataverseRentals_Spring;
GO

USE DataverseRentals_Spring;
GO

-- Permisos para el usuario de la aplicación (si el login existe en el servidor)
IF EXISTS (SELECT 1 FROM sys.server_principals WHERE name = 'rentals_user')
   AND NOT EXISTS (SELECT 1 FROM sys.database_principals WHERE name = 'rentals_user')
BEGIN
    CREATE USER rentals_user FOR LOGIN rentals_user;
    ALTER ROLE db_datareader ADD MEMBER rentals_user;
    ALTER ROLE db_datawriter ADD MEMBER rentals_user;
END
GO

-- ---------------------------------------------------------------------
--  Personas y acceso
-- ---------------------------------------------------------------------
IF OBJECT_ID('dbo.TiposUsuario', 'U') IS NULL
CREATE TABLE dbo.TiposUsuario (
    Id          INT IDENTITY(1,1) CONSTRAINT PK_TiposUsuario PRIMARY KEY,
    Nombre      NVARCHAR(50)  NOT NULL CONSTRAINT UQ_TiposUsuario_Nombre UNIQUE,
    Descripcion NVARCHAR(200) NULL
);
GO

IF OBJECT_ID('dbo.Usuarios', 'U') IS NULL
CREATE TABLE dbo.Usuarios (
    Id              INT IDENTITY(1,1) CONSTRAINT PK_Usuarios PRIMARY KEY,
    Nombre          NVARCHAR(100) NOT NULL,
    TipoDocumento   NVARCHAR(20)  NOT NULL
        CONSTRAINT CK_Usuarios_TipoDocumento CHECK (TipoDocumento IN (N'DNI', N'RUC', N'CE', N'Pasaporte')),
    NumeroDocumento NVARCHAR(20)  NOT NULL,
    Correo          NVARCHAR(100) NOT NULL CONSTRAINT UQ_Usuarios_Correo UNIQUE,
    UrlVoucher      NVARCHAR(500) NULL,
    ContratoPdf     NVARCHAR(500) NOT NULL CONSTRAINT DF_Usuarios_ContratoPdf DEFAULT N'',
    TipoUsuarioId   INT NOT NULL CONSTRAINT FK_Usuarios_TiposUsuario REFERENCES dbo.TiposUsuario(Id),
    CONSTRAINT UQ_Usuarios_Documento UNIQUE (TipoDocumento, NumeroDocumento)
);
GO

-- Cuentas de acceso (login). La clave se guarda con PBKDF2; las cuentas las crea el backend al arrancar.
IF OBJECT_ID('dbo.Cuentas', 'U') IS NULL
CREATE TABLE dbo.Cuentas (
    Id             INT IDENTITY(1,1) CONSTRAINT PK_Cuentas PRIMARY KEY,
    Correo         NVARCHAR(100) NOT NULL CONSTRAINT UQ_Cuentas_Correo UNIQUE,
    ClaveHash      NVARCHAR(255) NOT NULL,
    NombreCompleto NVARCHAR(100) NOT NULL,
    MfaSecreto     NVARCHAR(64)  NULL,
    MfaActivo      BIT NOT NULL CONSTRAINT DF_Cuentas_MfaActivo DEFAULT 0,
    Rol            NVARCHAR(30)  NOT NULL
        CONSTRAINT CK_Cuentas_Rol CHECK (Rol IN (N'Administrador', N'Inquilino')),
    Activa         BIT NOT NULL CONSTRAINT DF_Cuentas_Activa DEFAULT 1,
    FechaRegistro  DATETIME2 NOT NULL CONSTRAINT DF_Cuentas_FechaRegistro DEFAULT SYSDATETIME(),
    UsuarioId      INT NULL CONSTRAINT FK_Cuentas_Usuarios REFERENCES dbo.Usuarios(Id)
);
GO

-- ---------------------------------------------------------------------
--  Infraestructura
-- ---------------------------------------------------------------------
IF OBJECT_ID('dbo.Edificios', 'U') IS NULL
CREATE TABLE dbo.Edificios (
    Id        INT IDENTITY(1,1) CONSTRAINT PK_Edificios PRIMARY KEY,
    Nombre    NVARCHAR(100) NOT NULL,
    Direccion NVARCHAR(200) NOT NULL,
    Pisos     INT NOT NULL CONSTRAINT CK_Edificios_Pisos CHECK (Pisos BETWEEN 1 AND 100)
);
GO

IF OBJECT_ID('dbo.Departamentos', 'U') IS NULL
CREATE TABLE dbo.Departamentos (
    Id                 INT IDENTITY(1,1) CONSTRAINT PK_Departamentos PRIMARY KEY,
    Piso               INT NOT NULL CONSTRAINT CK_Departamentos_Piso CHECK (Piso BETWEEN 1 AND 100),
    NumeroDepartamento NVARCHAR(20) NOT NULL,
    AreaM2             DECIMAL(10,2) NOT NULL CONSTRAINT CK_Departamentos_Area CHECK (AreaM2 > 0),
    EstadoAcabados     NVARCHAR(30) NOT NULL
        CONSTRAINT CK_Departamentos_Estado CHECK (EstadoAcabados IN
            (N'Nuevo', N'Remodelado', N'En buen estado', N'Necesita reparaciones', N'Obsoleto')),
    EdificioId         INT NOT NULL CONSTRAINT FK_Departamentos_Edificios REFERENCES dbo.Edificios(Id),
    CONSTRAINT UQ_Departamentos_Numero UNIQUE (EdificioId, NumeroDepartamento)
);
GO

IF OBJECT_ID('dbo.Contratos', 'U') IS NULL
CREATE TABLE dbo.Contratos (
    Id                  INT IDENTITY(1,1) CONSTRAINT PK_Contratos PRIMARY KEY,
    DepartamentoId      INT NOT NULL CONSTRAINT FK_Contratos_Departamentos REFERENCES dbo.Departamentos(Id),
    UsuarioId           INT NOT NULL CONSTRAINT FK_Contratos_Usuarios REFERENCES dbo.Usuarios(Id),
    FechaInicioContrato DATE NOT NULL,
    FechaFinContrato    DATE NOT NULL,
    MontoAlquiler       DECIMAL(18,2) NOT NULL CONSTRAINT CK_Contratos_Monto CHECK (MontoAlquiler > 0),
    UrlVoucher          NVARCHAR(500) NULL,
    CONSTRAINT CK_Contratos_Fechas CHECK (FechaFinContrato >= FechaInicioContrato)
);
GO

IF OBJECT_ID('dbo.Medidores', 'U') IS NULL
CREATE TABLE dbo.Medidores (
    Id             INT IDENTITY(1,1) CONSTRAINT PK_Medidores PRIMARY KEY,
    NumeroSerie    NVARCHAR(50) NOT NULL,
    Tipo           INT NOT NULL CONSTRAINT CK_Medidores_Tipo CHECK (Tipo IN (1, 2, 3)),   -- 1=Luz 2=Agua 3=Gas
    DepartamentoId INT NOT NULL CONSTRAINT FK_Medidores_Departamentos REFERENCES dbo.Departamentos(Id)
);
GO

IF OBJECT_ID('dbo.LecturasMedidor', 'U') IS NULL
CREATE TABLE dbo.LecturasMedidor (
    Id           INT IDENTITY(1,1) CONSTRAINT PK_LecturasMedidor PRIMARY KEY,
    MedidorId    INT NOT NULL CONSTRAINT FK_Lecturas_Medidores REFERENCES dbo.Medidores(Id),
    FechaLectura DATETIME2 NOT NULL,
    Valor        DECIMAL(18,2) NOT NULL CONSTRAINT CK_Lecturas_Valor CHECK (Valor >= 0)
);
GO

IF OBJECT_ID('dbo.Proveedores', 'U') IS NULL
CREATE TABLE dbo.Proveedores (
    Id       INT IDENTITY(1,1) CONSTRAINT PK_Proveedores PRIMARY KEY,
    Nombre   NVARCHAR(100) NOT NULL,
    Ruc      NVARCHAR(11)  NOT NULL CONSTRAINT UQ_Proveedores_Ruc UNIQUE
        CONSTRAINT CK_Proveedores_Ruc CHECK (Ruc NOT LIKE N'%[^0-9]%' AND LEN(Ruc) = 11),
    Telefono NVARCHAR(20)  NOT NULL,
    Correo   NVARCHAR(100) NOT NULL
);
GO

-- ---------------------------------------------------------------------
--  Facturación
-- ---------------------------------------------------------------------
IF OBJECT_ID('dbo.Boletas', 'U') IS NULL
CREATE TABLE dbo.Boletas (
    Id                  INT IDENTITY(1,1) CONSTRAINT PK_Boletas PRIMARY KEY,
    ContratoId          INT NOT NULL CONSTRAINT FK_Boletas_Contratos REFERENCES dbo.Contratos(Id),
    FechaEmision        DATETIME2 NOT NULL,
    FechaVencimiento    DATETIME2 NOT NULL,
    ConsumoLuz          DECIMAL(18,2) NOT NULL CONSTRAINT DF_Boletas_Luz DEFAULT 0,
    ConsumoAgua         DECIMAL(18,2) NOT NULL CONSTRAINT DF_Boletas_Agua DEFAULT 0,
    ConsumoGas          DECIMAL(18,2) NOT NULL CONSTRAINT DF_Boletas_Gas DEFAULT 0,
    Arbitrios           DECIMAL(18,2) NOT NULL CONSTRAINT DF_Boletas_Arbitrios DEFAULT 0,
    MontoTotal          DECIMAL(18,2) NOT NULL,
    Estado              INT NOT NULL CONSTRAINT CK_Boletas_Estado CHECK (Estado BETWEEN 0 AND 3),  -- 0=Pendiente 1=Pagada 2=Vencida 3=Anulada
    FechaCreacion       DATETIME2 NOT NULL CONSTRAINT DF_Boletas_Creacion DEFAULT SYSDATETIME(),
    FechaActualizacion  DATETIME2 NULL,
    CONSTRAINT CK_Boletas_Fechas CHECK (FechaVencimiento >= FechaEmision)
);
GO

IF OBJECT_ID('dbo.DetallesBoleta', 'U') IS NULL
CREATE TABLE dbo.DetallesBoleta (
    Id       INT IDENTITY(1,1) CONSTRAINT PK_DetallesBoleta PRIMARY KEY,
    BoletaId INT NOT NULL CONSTRAINT FK_Detalles_Boletas REFERENCES dbo.Boletas(Id) ON DELETE CASCADE,
    Concepto NVARCHAR(200) NOT NULL,
    Monto    DECIMAL(18,2) NOT NULL
);
GO

IF OBJECT_ID('dbo.Pagos', 'U') IS NULL
CREATE TABLE dbo.Pagos (
    Id             INT IDENTITY(1,1) CONSTRAINT PK_Pagos PRIMARY KEY,
    ContratoId     INT NOT NULL CONSTRAINT FK_Pagos_Contratos REFERENCES dbo.Contratos(Id),
    DepartamentoId INT NOT NULL CONSTRAINT FK_Pagos_Departamentos REFERENCES dbo.Departamentos(Id),
    BoletaId       INT NOT NULL CONSTRAINT FK_Pagos_Boletas REFERENCES dbo.Boletas(Id),
    ConsumoLuz     DECIMAL(18,2) NOT NULL CONSTRAINT DF_Pagos_Luz DEFAULT 0,
    ConsumoAgua    DECIMAL(18,2) NOT NULL CONSTRAINT DF_Pagos_Agua DEFAULT 0,
    ConsumoGas     DECIMAL(18,2) NOT NULL CONSTRAINT DF_Pagos_Gas DEFAULT 0,
    Arbitrios      DECIMAL(18,2) NOT NULL CONSTRAINT DF_Pagos_Arbitrios DEFAULT 0,
    MontoAbonado   DECIMAL(18,2) NOT NULL CONSTRAINT CK_Pagos_Abonado CHECK (MontoAbonado > 0),
    SaldoPendiente DECIMAL(18,2) NOT NULL,
    MontoTotal     DECIMAL(18,2) NOT NULL,
    VoucherPdf     NVARCHAR(500) NULL,
    UrlVoucher     NVARCHAR(500) NULL,
    FechaPago      DATETIME2 NOT NULL CONSTRAINT DF_Pagos_Fecha DEFAULT SYSDATETIME()
);
GO

-- ---------------------------------------------------------------------
--  Operación
-- ---------------------------------------------------------------------
IF OBJECT_ID('dbo.Mantenimientos', 'U') IS NULL
CREATE TABLE dbo.Mantenimientos (
    Id                INT IDENTITY(1,1) CONSTRAINT PK_Mantenimientos PRIMARY KEY,
    Descripcion       NVARCHAR(500) NOT NULL,
    Categoria         NVARCHAR(20)  NOT NULL
        CONSTRAINT CK_Mantenimientos_Categoria CHECK (Categoria IN (N'Correctivo', N'Preventivo', N'Mejora')),
    CostoMateriales   DECIMAL(18,2) NOT NULL CONSTRAINT DF_Mant_Materiales DEFAULT 0,
    CostoManoObra     DECIMAL(18,2) NOT NULL CONSTRAINT DF_Mant_ManoObra DEFAULT 0,
    FechaRegistro     DATETIME2 NOT NULL CONSTRAINT DF_Mant_Registro DEFAULT SYSDATETIME(),
    FechaEjecucion    DATETIME2 NULL,
    FechaFinalizacion DATETIME2 NULL,
    Estado            NVARCHAR(20) NOT NULL
        CONSTRAINT CK_Mantenimientos_Estado CHECK (Estado IN (N'PENDIENTE', N'EN_PROCESO', N'FINALIZADO')),
    Observaciones     NVARCHAR(500) NULL,
    DepartamentoId    INT NOT NULL CONSTRAINT FK_Mant_Departamentos REFERENCES dbo.Departamentos(Id),
    EdificioId        INT NULL CONSTRAINT FK_Mant_Edificios REFERENCES dbo.Edificios(Id),
    BoletaId          INT NULL CONSTRAINT FK_Mant_Boletas REFERENCES dbo.Boletas(Id),
    ProveedorId       INT NOT NULL CONSTRAINT FK_Mant_Proveedores REFERENCES dbo.Proveedores(Id)
);
GO

IF OBJECT_ID('dbo.Soportes', 'U') IS NULL
CREATE TABLE dbo.Soportes (
    Id              INT IDENTITY(1,1) CONSTRAINT PK_Soportes PRIMARY KEY,
    Descripcion     NVARCHAR(500) NOT NULL,
    FechaRegistro   DATETIME2 NOT NULL CONSTRAINT DF_Soportes_Registro DEFAULT SYSDATETIME(),
    FechaCierre     DATETIME2 NULL,
    Estado          NVARCHAR(20) NOT NULL
        CONSTRAINT CK_Soportes_Estado CHECK (Estado IN (N'PENDIENTE', N'EN_PROCESO', N'RESUELTO')),
    Prioridad       NVARCHAR(10) NOT NULL
        CONSTRAINT CK_Soportes_Prioridad CHECK (Prioridad IN (N'Alta', N'Media', N'Baja')),
    Observaciones   NVARCHAR(500) NULL,
    DepartamentoId  INT NOT NULL CONSTRAINT FK_Soportes_Departamentos REFERENCES dbo.Departamentos(Id),
    UsuarioId       INT NOT NULL CONSTRAINT FK_Soportes_Usuarios REFERENCES dbo.Usuarios(Id),
    MantenimientoId INT NULL CONSTRAINT FK_Soportes_Mantenimientos REFERENCES dbo.Mantenimientos(Id)
);
GO

IF OBJECT_ID('dbo.Encuestas', 'U') IS NULL
CREATE TABLE dbo.Encuestas (
    Id            INT IDENTITY(1,1) CONSTRAINT PK_Encuestas PRIMARY KEY,
    UsuarioId     INT NOT NULL CONSTRAINT FK_Encuestas_Usuarios REFERENCES dbo.Usuarios(Id),
    Calificacion  INT NOT NULL CONSTRAINT CK_Encuestas_Calificacion CHECK (Calificacion BETWEEN 1 AND 5),
    Comentario    NVARCHAR(500) NOT NULL,
    FechaRegistro DATETIME2 NOT NULL CONSTRAINT DF_Encuestas_Fecha DEFAULT SYSDATETIME()
);
GO

-- =====================================================================
--  Datos de prueba (solo si la base está vacía)
-- =====================================================================
IF NOT EXISTS (SELECT 1 FROM dbo.TiposUsuario)
BEGIN
    DECLARE @hoy       DATETIME2 = CAST(CAST(GETDATE() AS DATE) AS DATETIME2);
    DECLARE @mesActual DATETIME2 = DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1);
    DECLARE @mesPasado DATETIME2 = DATEADD(MONTH, -1, @mesActual);

    INSERT INTO dbo.TiposUsuario (Nombre, Descripcion) VALUES
        (N'Administrador', N'Acceso total al sistema de gestión'),
        (N'Inquilino',     N'Residente con contrato de alquiler vigente'),
        (N'Propietario',   N'Dueño de una o más unidades inmobiliarias'),
        (N'Mantenimiento', N'Personal técnico de reparaciones'),
        (N'Conserje',      N'Personal de vigilancia y atención en el edificio');

    INSERT INTO dbo.Usuarios (Nombre, TipoDocumento, NumeroDocumento, Correo, UrlVoucher, ContratoPdf, TipoUsuarioId) VALUES
        (N'Carlos Ramírez',        N'DNI', N'45678912',  N'carlos.ramirez@correo.pe',    N'https://ejemplo.com/voucher-1', N'/uploads/contrato-carlos-ramirez.pdf', 2),
        (N'María Torres',          N'DNI', N'47891234',  N'maria.torres@correo.pe',      NULL, N'pendiente.pdf', 2),
        (N'Luis Fernández',        N'CE',  N'001234567', N'luis.fernandez@correo.pe',    NULL, N'', 2),
        (N'Administrador General', N'DNI', N'40123456',  N'admin@dataverserentals.pe',   NULL, N'', 1),
        (N'Ana Salazar',           N'DNI', N'43219876',  N'ana.salazar@correo.pe',       NULL, N'', 3);

    INSERT INTO dbo.Edificios (Nombre, Direccion, Pisos) VALUES
        (N'Torre Central',          N'Av. Arequipa 1200',   12),
        (N'Residencial Miraflores', N'Calle Berlín 340',     8),
        (N'Edificio San Isidro',    N'Av. Javier Prado 850', 15);

    INSERT INTO dbo.Departamentos (Piso, NumeroDepartamento, AreaM2, EstadoAcabados, EdificioId) VALUES
        (3, N'302-A',  75.50, N'Nuevo',                 1),
        (5, N'501',    90.00, N'Remodelado',            1),
        (2, N'201-B',  62.25, N'Necesita reparaciones', 2),
        (8, N'804',   110.00, N'En buen estado',        3);

    INSERT INTO dbo.Contratos (DepartamentoId, UsuarioId, FechaInicioContrato, FechaFinContrato, MontoAlquiler, UrlVoucher) VALUES
        (1, 1, DATEADD(DAY, -300, CAST(GETDATE() AS DATE)), DATEADD(DAY,   45, CAST(GETDATE() AS DATE)), 1800.00, N'https://ejemplo.com/voucher-1'),
        (3, 2, DATEADD(DAY, -100, CAST(GETDATE() AS DATE)), DATEADD(DAY,  260, CAST(GETDATE() AS DATE)), 1350.50, NULL),
        (4, 3, DATEADD(DAY, -340, CAST(GETDATE() AS DATE)), DATEADD(DAY,   20, CAST(GETDATE() AS DATE)), 2400.00, NULL);

    INSERT INTO dbo.Medidores (NumeroSerie, Tipo, DepartamentoId) VALUES
        (N'LZ-2026-0001', 1, 1), (N'AG-2026-0001', 2, 1), (N'GS-2026-0001', 3, 2),
        (N'LZ-2026-0002', 1, 3), (N'AG-2026-0002', 2, 4);

    INSERT INTO dbo.LecturasMedidor (MedidorId, FechaLectura, Valor) VALUES
        (1, DATEADD(DAY, -60, @hoy), 1250.50), (1, DATEADD(DAY, -30, @hoy), 1398.75),
        (2, DATEADD(DAY, -30, @hoy),   84.20), (3, DATEADD(DAY, -28, @hoy),   36.90),
        (4, DATEADD(DAY,  -5, @hoy), 2210.00), (5, DATEADD(DAY,  -2, @hoy),   61.35);

    INSERT INTO dbo.Proveedores (Nombre, Ruc, Telefono, Correo) VALUES
        (N'Carlos Ramírez (Técnico General)',            N'10456789012', N'987654321',     N'carlos.ramirez@tecnico.pe'),
        (N'Constructora e Inmobiliaria S.A.C.',          N'20512345678', N'(01) 444-5555', N'contacto@constructora.pe'),
        (N'Servicios Integrales de Gas y Electricidad',  N'20598765432', N'912345678',     N'ventas@serviciosintegrales.pe');

    INSERT INTO dbo.Boletas (ContratoId, FechaEmision, FechaVencimiento, ConsumoLuz, ConsumoAgua, ConsumoGas, Arbitrios, MontoTotal, Estado) VALUES
        (1, @mesPasado, DATEADD(DAY, 7, @mesPasado), 145.30, 62.10, 38.40, 55.00, 2100.80, 0),
        (2, @mesActual, DATEADD(DAY, 7, @mesActual),  98.20, 45.60,  0.00, 48.75, 1543.05, 0),
        (3, @mesPasado, DATEADD(DAY, 7, @mesPasado), 210.50, 75.30, 52.80, 80.00, 2818.60, 1),
        (1, @mesActual, DATEADD(DAY, 7, @mesActual), 120.00, 55.00, 30.00, 55.00, 2060.00, 0);

    INSERT INTO dbo.DetallesBoleta (BoletaId, Concepto, Monto) VALUES
        (1, N'Alquiler Base', 1800.00), (1, N'Arbitrios Municipales', 55.00), (1, N'Consumo Agua', 62.10), (1, N'Consumo Luz', 145.30), (1, N'Consumo Gas', 38.40),
        (2, N'Alquiler Base', 1350.50), (2, N'Arbitrios Municipales', 48.75), (2, N'Consumo Agua', 45.60), (2, N'Consumo Luz',  98.20),
        (3, N'Alquiler Base', 2400.00), (3, N'Arbitrios Municipales', 80.00), (3, N'Consumo Agua', 75.30), (3, N'Consumo Luz', 210.50), (3, N'Consumo Gas', 52.80),
        (4, N'Alquiler Base', 1800.00), (4, N'Arbitrios Municipales', 55.00), (4, N'Consumo Agua', 55.00), (4, N'Consumo Luz', 120.00), (4, N'Consumo Gas', 30.00);

    INSERT INTO dbo.Pagos (ContratoId, DepartamentoId, BoletaId, ConsumoLuz, ConsumoAgua, ConsumoGas, Arbitrios,
                           MontoAbonado, SaldoPendiente, MontoTotal, VoucherPdf, UrlVoucher, FechaPago) VALUES
        (3, 4, 3, 210.50, 75.30, 52.80, 80.00, 2818.60,   0.00, 2818.60, NULL, N'https://ejemplo.com/voucher-3', DATEADD(DAY, -10, SYSDATETIME())),
        (1, 1, 4, 120.00, 55.00, 30.00, 55.00, 1500.00, 560.00, 2060.00, NULL, NULL,                            DATEADD(DAY,  -3, SYSDATETIME()));

    INSERT INTO dbo.Mantenimientos (Descripcion, Categoria, CostoMateriales, CostoManoObra, FechaRegistro, FechaEjecucion,
                                    FechaFinalizacion, Estado, Observaciones, DepartamentoId, EdificioId, BoletaId, ProveedorId) VALUES
        (N'Reparación de filtración de tubería principal',            N'Correctivo', 120.50, 180.00, '2026-05-01', NULL,         NULL, N'PENDIENTE',  N'Usar sellador de alta resistencia', 1, 1, NULL, 1),
        (N'Mantenimiento preventivo de ascensor y tablero eléctrico', N'Preventivo', 350.00, 500.00, '2026-04-15', '2026-04-18', NULL, N'EN_PROCESO', N'Revisión anual obligatoria',        2, 1, NULL, 2);

    INSERT INTO dbo.Soportes (Descripcion, FechaRegistro, FechaCierre, Estado, Prioridad, Observaciones, DepartamentoId, UsuarioId, MantenimientoId) VALUES
        (N'Fuga en lavadero',         DATEADD(DAY,  -6, SYSDATETIME()), NULL,                              N'PENDIENTE',  N'Alta',  N'',                                   1, 1, NULL),
        (N'Cortocircuito en cocina',  DATEADD(DAY,  -4, SYSDATETIME()), NULL,                              N'PENDIENTE',  N'Alta',  N'',                                   3, 2, NULL),
        (N'Revisión de ascensores',   DATEADD(DAY, -20, SYSDATETIME()), NULL,                              N'EN_PROCESO', N'Media', N'Se coordinó la visita del técnico', 2, 1, 2),
        (N'Cambio de chapa',          DATEADD(DAY, -30, SYSDATETIME()), DATEADD(DAY, -25, SYSDATETIME()),  N'RESUELTO',   N'Baja',  N'Chapa reemplazada',                  1, 1, NULL);

    INSERT INTO dbo.Encuestas (UsuarioId, Calificacion, Comentario, FechaRegistro) VALUES
        (1, 5, N'Excelente atención del personal de mantenimiento.',                          DATEADD(DAY,  -6, SYSDATETIME())),
        (2, 4, N'Buen servicio, pero la respuesta a los tickets podría ser más rápida.',      DATEADD(DAY, -12, SYSDATETIME())),
        (3, 2, N'Hubo demoras en la reparación del ascensor.',                                DATEADD(DAY, -20, SYSDATETIME())),
        (1, 5, N'Las boletas llegan a tiempo y son claras.',                                  DATEADD(DAY, -35, SYSDATETIME()));
END
GO
