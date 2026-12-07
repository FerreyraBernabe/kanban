### Etapa 0: Inicialización y Estructura de Capas

_Objetivo: Tener la solución vacía compilando con las dependencias apuntando estrictamente hacia adentro._

- [x] Inicializar el repositorio Git (`git init`) y agregar un `.gitignore` para .NET y Node.js.
- [x] Crear la solución vacía `Kanban.sln` y los proyectos en `src/` (`Domain`, `Application`, `Infrastructure`, `Api`) más `tests/Kanban.Domain.Tests`.
- [ ] Configurar las referencias entre proyectos: `Application` → `Domain`; `Infrastructure` → `Application`; `Api` → `Application` e `Infrastructure`; `Domain.Tests` → `Domain`.
- [x] Eliminar los archivos autogenerados de plantilla (`Class1.cs`, `WeatherForecast.cs`, `UnitTest1.cs`).
- [x] Verificar que `dotnet build` compile sin errores y hacer el primer commit (`chore: initial clean architecture solution`).

### Etapa 1: Núcleo del Dominio (`KanbanFlow.Domain`)

_Objetivo: Modelar las reglas de negocio en C# puro, sin saber que existe una base de datos o una API._

- [ ] Crear la excepción personalizada `DomainRuleException` para representar violaciones de reglas del negocio.
- [ ] Implementar la entidad `TaskCard` con propiedades encapsuladas (`private set`) y métodos explícitos para actualizar su título o descripción.
- [ ] Implementar la entidad `Column` con su propiedad `WipLimit`, una lista privada de tarjetas expuesta como `IReadOnlyCollection<TaskCard>` y validación al agregar tarjetas.
- [ ] Implementar el agregado raíz `Board` que administre sus columnas y exponga el método `MoveCard(cardId, targetColumnId)` validando que la columna destino no supere su límite WIP.
- [ ] Revisar `KanbanFlow.Domain.csproj` para confirmar que tiene **cero paquetes NuGet** instalados.

### Etapa 2: Pruebas Unitarias del Dominio (`KanbanFlow.Domain.Tests`)

_Objetivo: Garantizar que tus reglas de negocio funcionan de forma aislada antes de tocar infraestructura._

- [ ] Escribir test para comprobar la creación válida de un tablero y el agregado de columnas con límites WIP positivos.
- [ ] Escribir test que verifique el lanzamiento de `DomainRuleException` al intentar crear una columna con límite WIP menor o igual a cero.
- [ ] Escribir test para mover una tarjeta entre dos columnas con espacio disponible (verificando que desaparece de la columna origen y aparece en la destino).
- [ ] Escribir test que verifique el lanzamiento de `DomainRuleException` al intentar mover una tarjeta hacia una columna que ya alcanzó su límite WIP.
- [ ] Ejecutar `dotnet test` desde la terminal y confirmar que todas las pruebas pasen en verde.

### Etapa 3: Casos de Uso y Contratos (`KanbanFlow.Application`)

_Objetivo: Orquestar las acciones del sistema mediante interfaces y objetos de transferencia (DTOs)._

- [ ] Definir la interfaz `IBoardRepository` con los métodos mínimos necesarios (`GetByIdAsync`, `AddAsync`, `SaveChangesAsync`).
- [ ] Definir los DTOs de entrada y salida (ej. `BoardDto`, `ColumnDto`, `MoveCardRequest`) para no filtrar entidades de dominio hacia la capa web.
- [ ] Implementar los casos de uso principales: `CreateBoardUseCase`, `AddColumnUseCase`, `CreateTaskCardUseCase` y `MoveTaskCardUseCase`.
- [ ] Crear un método de extensión `AddApplication()` para registrar los casos de uso en el contenedor de dependencias.

### Etapa 4: Persistencia (`KanbanFlow.Infrastructure`)

_Objetivo: Conectar Entity Framework Core respetando el encapsulamiento de tus entidades._

- [ ] Instalar EF Core y el proveedor SQLite únicamente en `KanbanFlow.Infrastructure`.
- [ ] Crear `KanbanDbContext` y configurar el mapeo de constructores privados y colecciones de solo lectura mediante Fluent API (`IEntityTypeConfiguration`).
- [ ] Implementar `BoardRepository` cumpliendo `IBoardRepository` (asegurando la carga de columnas y tarjetas mediante `.Include()`).
- [ ] Generar la primera migración (`dotnet ef migrations add InitialCreate`) y aplicarla para crear el archivo `.db` local.

### Etapa 5: Exposición HTTP (`KanbanFlow.Api`)

_Objetivo: Traducir peticiones HTTP a casos de uso y errores de dominio a códigos de estado claros._

- [ ] Registrar `AddApplication()` y `AddInfrastructure()` en `Program.cs`.
- [ ] Implementar un middleware global (o `IExceptionHandler`) que atrape `DomainRuleException` y responda con HTTP `422 Unprocessable Entity` (o `400 Bad Request`) devolviendo el mensaje del dominio.
- [ ] Configurar CORS para habilitar peticiones desde el puerto local de Vite (`http://localhost:5173`).
- [ ] Implementar los endpoints REST (Controladores o Minimal APIs) para obtener el tablero, crear columnas, crear tarjetas y mover tarjetas.
- [ ] Probar todos los endpoints usando Swagger o un archivo `.http` verificando tanto los casos exitosos como el rechazo por límite WIP.

### Etapa 6: Cliente Mínimo (`client` en React + TypeScript)

_Objetivo: Cerrar el circuito completo consumiendo tu propia API desde una interfaz limpia._

- [ ] Inicializar el frontend con Vite (`react-ts`) y limpiar los archivos de ejemplo de `src/`.
- [ ] Crear las interfaces TypeScript que representen los DTOs recibidos desde `KanbanFlow.Api`.
- [ ] Implementar el módulo `src/services/boardService.ts` para centralizar las llamadas `fetch` o `axios` y extraer los mensajes de error HTTP.
- [ ] Construir la vista del tablero renderizando las columnas en horizontal y mostrando el indicador visual `tarjetasActuales / wipLimit`.
- [ ] Agregar formularios simples para crear columnas y tarjetas, junto con botones (`←` / `→`) en cada tarjeta para moverla de columna.
- [ ] Mostrar en pantalla el mensaje exacto de error del backend cuando el usuario intente mover una tarjeta a una columna llena.

### Etapa 7: Auditoría Arquitectónica y Cierre

_Objetivo: Validar la calidad de lo construido y dejar el proyecto listo para escalar._

- [ ] Revisar el historial de commits (`git log --oneline`) para asegurar que el progreso quedó documentado de forma ordenada.
- [ ] Auditar las referencias de todos los `.csproj` para confirmar que no quedó ninguna dependencia invertida.
- [ ] _(Opcional — Puente DevOps)_ Escribir un `Dockerfile` para `KanbanFlow.Api` y un `docker-compose.yml` para levantar toda la aplicación con un solo comando.
