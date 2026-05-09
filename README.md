# Sistema de Gestión de Academias

Sistema web integral para la administración de academias de cualquier rubro (deportes, danza, música, idiomas, etc.). Gestiona el ciclo completo: inscripciones, asistencia, caja y configuración.

## Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| Framework | ASP.NET Core 10 MVC |
| ORM | Entity Framework Core 10 (Code-First) |
| Base de datos | SQL Server |
| Autenticación | ASP.NET Core Identity |
| Exportación | ClosedXML (Excel) |
| UI | Razor Views + Bootstrap |

## Funcionalidades

### Módulos principales
- **Dashboard** — KPIs (alumnos, instructores, actividades activas), gráficos de inscritos y estado de pagos, calendario interactivo de actividades
- **Gestión de Alumnos** — CRUD con foto de perfil, búsqueda y paginación, historial de inscripciones
- **Gestión de Instructores** — CRUD completo con especialidad y estado
- **Categorías** — Clasificación de actividades con toggle de estado rápido
- **Actividades (Cursos/Talleres)** — CRUD con imagen, cronograma (días/horario), cupo máximo, costo y generación automática de sesiones de clase. Exportación a Excel
- **Inscripciones** — Control de cupos, sistema de descuentos (Hermanos −10%, Referido −5%, Beca 100%), múltiples métodos de pago (Efectivo, Tarjeta, Yape/Plin, Transferencia), estados (Pendiente, Pagado, Becado)
- **Asistencia** — Cronograma auto-generado por actividad, toma de asistencia con estados (Presente, Tardanza, Falta, Justificado) y observaciones por alumno
- **Caja Diaria** — Apertura/cierre de caja, registro de gastos, desglose Efectivo vs. Digital, arqueo final
- **Configuración** — Datos de empresa, logo, moneda y zona horaria (acceso exclusivo Admin)

### Roles
| Rol | Permisos |
|-----|---------|
| Admin | Acceso completo + configuración del sistema |
| Secretaria | Alumnos, inscripciones, actividades, caja |
| Instructor | Acceso limitado (en desarrollo) |

## Base de Datos

**Motor:** SQL Server  
**Nombre:** `AcademiaDB`

### Entidades principales
`Alumno` · `Instructor` · `Categoria` · `Actividad` · `Inscripcion` · `SesionClase` · `Asistencia` · `CajaDiaria` · `Gasto` · `Configuracion`

## Arquitectura

Patrón **MVC** con acceso a datos via EF Core DbContext, `PaginatedList<T>` genérico para paginación y seeder de datos iniciales en Program.cs.

```
SistemaGestionAcademias/
├── Controllers/     # 9 controllers MVC (40+ acciones)
├── Models/          # 10 entidades + ViewModels
├── Data/            # ApplicationDbContext (hereda IdentityDbContext) + SembradorDatos
├── Services/        # ConfiguracionService
├── Helpers/         # PaginatedList<T>
├── Views/           # Vistas Razor
├── Areas/Identity/  # Autenticación (Razor Pages)
├── Migrations/      # Migraciones EF Core
└── wwwroot/         # Estáticos e imágenes subidas
```

## Configuración y Puesta en Marcha

### Prerrequisitos
- .NET 10 SDK
- SQL Server (local o remoto)

### Pasos

1. Clonar el repositorio
2. Actualizar la connection string en `appsettings.json`:
   ```json
   "ConnectionStrings": {
     "DefaultConnection": "Server=TU_SERVIDOR;Database=AcademiaDB;Trusted_Connection=True;TrustServerCertificate=True;"
   }
   ```
3. Aplicar migraciones:
   ```bash
   dotnet ef database update
   ```
4. Ejecutar la aplicación:
   ```bash
   dotnet run
   ```

### Credenciales por defecto
| Campo | Valor |
|-------|-------|
| Email | `admin@academia.com` |
| Rol | Admin |

> La contraseña se configura al registrar el usuario por primera vez.

## Capturas de Pantalla

### Dashboard — KPIs y Agenda Académica
![Dashboard](docs/screenshots/Dashboard.png)

### Directorio de Alumnos
![Alumnos](docs/screenshots/Lista%20de%20Alumnos.png)

### Libro de Matrículas
![Matriculas](docs/screenshots/Matr%C3%ADculas.png)

### Arqueo de Caja
![Caja](docs/screenshots/Caja.png)

## Licencia

Proyecto de portafolio personal — uso educativo.
