# Entrega 2 — Sprints y Épicas

## Cambios realizados

La implementación actual incluye gestión de **Sprints** y **Épicas** tanto en el backend como en la interfaz web, con pruebas unitarias, de componentes, de integración y E2E.

Este documento corresponde al estado revisado de la rama `PPDS-10-definir-estrategia-de-pruebas`, commit `7284edd`.

El backend mantiene la arquitectura:

```text
Route → Controller → Repository → PostgreSQL
```

Se reutilizan las tablas `sprints` y `work_items`, manteniendo la separación entre validaciones HTTP y acceso a datos.

## Gestión de Sprints

La funcionalidad utiliza la tabla `sprints` y permite:

- Crear y listar sprints de un proyecto.
- Consultar un sprint por identificador.
- Editar nombre, objetivo, estado y fechas.
- Eliminar un sprint.
- Asignar elementos de trabajo a un sprint.
- Devolver elementos al backlog.

Los estados disponibles son:

| Estado | Significado |
|---|---|
| `PLANNED` | Planificado; estado inicial. |
| `ACTIVE` | Activo. |
| `COMPLETED` | Completado. |
| `CANCELLED` | Cancelado. |

La relación utiliza `work_items.sprint_id`:

```text
sprint_id = UUID → elemento asignado a un sprint
sprint_id = NULL → elemento en el backlog
```

### Validaciones y comportamiento

- El nombre es obligatorio, se recortan sus espacios exteriores y admite hasta 100 caracteres.
- Las fechas son opcionales y deben ser fechas válidas con formato `AAAA-MM-DD`.
- La fecha de término no puede ser anterior a la de inicio.
- El sprint asignado debe existir y pertenecer al mismo proyecto.
- No se permite asignar una épica a un sprint.
- Al eliminar un sprint, PostgreSQL establece `sprint_id = NULL` en sus elementos mediante `ON DELETE SET NULL`.

### Interfaz web

La página `/projects/:projectId/sprints` permite:

- Crear, editar y eliminar sprints mediante formularios y confirmaciones.
- Consultar objetivo, fechas, estado, cantidad de tareas y puntos.
- Mover tareas entre backlog y sprints.
- Seleccionar como destino el backlog y los sprints planificados o activos.
- Ver primero el sprint activo y al final los completados y cancelados.
- Recibir una advertencia cuando hay varios sprints activos, sin bloquear la operación.
- Consultar sprints en modo de solo lectura cuando el proyecto está archivado.

## Gestión de Épicas

Las épicas se almacenan en `work_items` con:

```text
type = 'EPIC'
```

Los tipos de elementos de trabajo continúan siendo:

```text
work_items
├── EPIC
├── STORY
├── TASK
└── BUG
```

La funcionalidad permite:

- Crear y listar épicas no archivadas.
- Consultar una épica no archivada por identificador.
- Editar sus datos y estado.
- Archivar épicas.
- Asociar y desvincular elementos de trabajo.

Los estados son `TODO`, `IN_PROGRESS` y `DONE`. Las nuevas épicas comienzan en `TODO`.

### Validaciones y asociaciones

La asociación directa utiliza `parent_id` y comprueba que:

- La épica exista, no esté archivada y pertenezca al mismo proyecto.
- El padre seleccionado sea de tipo `EPIC`.
- El elemento asociado pertenezca al proyecto y no sea otra épica.
- `epicId` sea un UUID válido o `null`.

Para quitar una asociación:

```json
{
  "epicId": null
}
```

También se validan la prioridad, el título de hasta 200 caracteres, la estimación entera no negativa, la fecha límite y el identificador del creador.

### Archivo e interfaz web

- Archivar una épica establece `is_archived = TRUE`; no elimina físicamente el registro.
- La épica archivada desaparece del listado y su consulta individual devuelve `404`.
- Sus tareas conservan la referencia, pero no se admiten nuevas asociaciones a esa épica.
- La página `/projects/:projectId/epics` permite crear, editar y archivar épicas.
- Se muestra el avance y se permite abrir el tablero filtrado por épica.
- El detalle del proyecto muestra un resumen de épicas.
- Las tareas vinculadas a una historia heredan visualmente su épica; la interfaz evita sustituir ese vínculo desde la ficha.
- El cálculo de avance considera hijos directos para evitar duplicar puntos de historias y subtareas.
- En proyectos archivados, la interfaz es de solo lectura.

# Endpoints incorporados

## Sprints

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/projects/:id/sprints` | Lista los sprints del proyecto. |
| `GET` | `/api/projects/:id/sprints/:sprintId` | Obtiene un sprint por ID. |
| `POST` | `/api/projects/:id/sprints` | Crea un sprint. |
| `PUT` | `/api/projects/:id/sprints/:sprintId` | Actualiza datos y estado. |
| `DELETE` | `/api/projects/:id/sprints/:sprintId` | Elimina el sprint. |
| `PATCH` | `/api/projects/:id/work-items/:itemId/sprint` | Asigna un sprint o devuelve al backlog mediante `sprintId: null`. |

## Épicas

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/projects/:id/epics` | Lista las épicas no archivadas. |
| `GET` | `/api/projects/:id/epics/:epicId` | Obtiene una épica no archivada. |
| `POST` | `/api/projects/:id/epics` | Crea una épica. |
| `PUT` | `/api/projects/:id/epics/:epicId` | Actualiza datos y estado. |
| `DELETE` | `/api/projects/:id/epics/:epicId` | Archiva la épica. |
| `PATCH` | `/api/projects/:id/work-items/:itemId/epic` | Asocia o desvincula una épica mediante `epicId: null`. |

# Estrategia de pruebas

La implementación dispone de cuatro niveles:

| Nivel | Herramientas | Alcance |
|---|---|---|
| Unitarias API | Jest | Controllers aislados con repositories simulados. |
| Componentes y utilidades web | Vitest y Testing Library | Formularios, estados, errores e interacción con API simulada. |
| Integración API | Jest, Supertest y PostgreSQL | Rutas, controllers, repositories y persistencia real. |
| E2E | Playwright con Chromium | Recorridos completos en navegador. |

La presencia de estos casos describe la cobertura implementada; no acredita por sí sola una ejecución aprobada.

## Pruebas unitarias

Los repositories se reemplazan mediante `jest.mock()` y `jest.MockedFunction`, evitando conexiones con PostgreSQL.

```text
Request simulada → Controller → Repository simulado → Response simulada
```

### Sprint Controller

Archivo: `apps/api/tests/unit/sprint.controller.test.ts`.

| Caso | Resultado esperado |
|---|---|
| Crear un sprint válido | `201 Created` y llamada al repository. |
| Crear sin nombre | `400 Bad Request`, sin creación. |
| Fecha final anterior al inicio | `400 Bad Request`. |
| Asignar un elemento a un sprint del proyecto | `200 OK`. |
| Asignar un sprint no encontrado dentro del proyecto | `400 Bad Request`. |
| Enviar un `sprintId` con formato inválido | `400 Bad Request`, sin consultar ni actualizar el repository. |

### Epic Controller

Archivo: `apps/api/tests/unit/epic.controller.test.ts`.

| Caso | Resultado esperado |
|---|---|
| Asociar un elemento a una épica | `200 OK` y llamada al repository. |
| Asociar una épica no encontrada dentro del proyecto | `400 Bad Request`. |
| Quitar la asociación con `epicId: null` | `200 OK`. |
| Asociar un elemento inexistente | `404 Not Found`. |
| Enviar un `epicId` con formato inválido | `400 Bad Request`, sin consultar ni actualizar el repository. |

# Pruebas de integración

Estas pruebas ejecutan el flujo real:

```text
Supertest → Express → Route → Controller → Repository → PostgreSQL
```

No se sustituyen los repositories por mocks. Se utiliza una base de pruebas separada de desarrollo y se preparan datos para los casos.

## Sprints

Archivo: `apps/api/tests/integration/sprint.integration.test.ts`.

| Cobertura | Comprobación |
|---|---|
| Creación | Inserción y respuesta del endpoint `POST`. |
| Listado | Recuperación de los sprints del proyecto. |
| Asignación | Actualización de `work_items.sprint_id`. |
| Backlog | Restablecimiento de `sprint_id` a `NULL`. |
| Fechas | Rechazo de fechas inválidas o inconsistentes y devolución en formato `AAAA-MM-DD`. |
| Nombre | Rechazo de nombres que superan el límite. |
| Identificadores | Manejo de IDs de ruta inválidos y rechazo de `sprintId` inválido. |
| Proyecto inexistente | Respuesta `404` al crear. |
| Tipo de elemento | Rechazo de asignación de una épica a un sprint. |
| Consulta, edición y eliminación | El caso de formato de fechas también realiza `GET` por ID, `PUT` y `DELETE`. |

## Épicas

Archivo: `apps/api/tests/integration/epic.integration.test.ts`.

| Cobertura | Comprobación |
|---|---|
| Creación | Inserción de un elemento de tipo `EPIC`. |
| Listado | Filtrado de elementos por tipo. |
| Consulta individual | Recuperación por ID y `404` para recursos inexistentes o archivados. |
| Edición | Actualización mediante `PUT`. |
| Archivo | Cambio de estado de archivo y exclusión del listado. |
| Asociación y desvinculación | Actualización de `parent_id` a una épica o a `NULL`. |
| Épica inexistente o archivada | Rechazo de nuevas asociaciones. |
| Identificadores | Manejo de IDs de ruta y asociaciones inválidas. |
| Datos de entrada | Validación de estimaciones, fechas y creador. |
| Proyecto o creador inexistente | Manejo de referencias inexistentes. |
| Fechas de respuesta | Conservación del formato `AAAA-MM-DD`. |

# Pruebas de componentes web

## Sprints

Archivo: `apps/web/src/pages/SprintsPage.test.tsx`.

Se comprueban:

- Carga, listado, orden y estados vacíos.
- Presentación de fechas, objetivo, tareas y puntos.
- Creación y edición, incluidas validaciones de nombre y fechas.
- Movimiento entre backlog y sprints.
- Destinos disponibles según el estado del sprint.
- Eliminación con confirmación y devolución de tareas al backlog.
- Advertencia de varios sprints activos.
- Manejo de errores y reintentos.
- Vista de solo lectura para proyectos archivados.

## Épicas

Archivo: `apps/web/src/pages/EpicsPage.test.tsx`.

Se comprueban:

- Carga, listado y estados vacíos.
- Cálculo del avance, incluidos elementos archivados.
- Creación y edición de épicas.
- Apertura del formulario mediante `?nueva`.
- Archivo con confirmación y cancelación.
- Errores de la API y recuperación.
- Vista de solo lectura para proyectos archivados.

# Pruebas E2E

Los recorridos de estas funcionalidades están definidos en:

- `tests/e2e/sprints.spec.ts`.
- `tests/e2e/epics.spec.ts`.

Incluyen creación de sprints, asignación desde el backlog y eliminación; creación de épicas, asociación de tareas, filtrado del tablero, edición de estado, archivo y acceso desde el resumen del proyecto.

Playwright utiliza Chromium y una sesión preparada por `auth.setup.ts`. En CI se configura un worker, hasta dos reintentos y captura de traza en el primer reintento.

# Ejecución de pruebas

Requisitos: Node.js 24, Docker, Docker Compose y dependencias instaladas.

Desde la raíz del repositorio:

```bash
npm ci

# Unitarias de la API
npm run test:unit -w apps/api

# Componentes y utilidades web
npm run test -w apps/web

# Base aislada e integración de API
npm run db:test:up
npm run test:integration
```

Para E2E, preparar `.env` a partir de `.env.example` si no existe y disponer de una instancia de pruebas con esquema y datos iniciales:

```bash
docker compose up -d --build

# Sprints y épicas, junto con la preparación de sesión
npm run test:e2e -- tests/e2e/sprints.spec.ts tests/e2e/epics.spec.ts
```

El comando general `npm run test:unit` ejecuta tanto las unitarias de API como los tests de componentes y utilidades web.

# Consideraciones de implementación

- Las rutas utilizan `:id` como identificador del proyecto.
- Los controllers validan entradas y generan respuestas HTTP.
- Los repositories contienen las consultas de acceso a PostgreSQL.
- Las restricciones de solo lectura descritas corresponden a la interfaz; no implican un bloqueo equivalente en todos los endpoints.
- La cobertura existente no equivale a cobertura exhaustiva de todos los estados, errores y asociaciones entre proyectos.
- Esta revisión documentó el código y las pruebas presentes; no volvió a ejecutar las suites ni establece un nuevo total de pruebas aprobadas.

# Resultado

Sprints y Épicas cuentan con backend, interfaz web y pruebas en cuatro niveles.

Se elimina la observación anterior que declaraba pendientes las pruebas de `GET` por ID, `PUT` y `DELETE`: estas operaciones ya están ejercitadas en integración. En Sprints aparecen dentro del caso que verifica el formato de las fechas; en Épicas existen casos específicos de consulta, edición y archivo.

Las mejoras posteriores pueden centrarse en ampliar casos límite, asociaciones entre proyectos y escenarios negativos, respaldando cada ejecución final con sus reportes.