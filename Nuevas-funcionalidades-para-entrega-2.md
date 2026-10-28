# Entrega 2 — Sprints y Épicas

## Cambios realizados

Para la segunda entrega se incorporaron dos nuevas funcionalidades al sistema:

- Gestión de **Sprints**.
- Gestión de **Épicas**.

Ambas funcionalidades se integraron manteniendo la arquitectura utilizada actualmente en el backend:

```text
Route → Controller → Repository → PostgreSQL
```

La implementación reutiliza el modelo de datos definido previamente, evitando crear estructuras redundantes.

---

## Gestión de Sprints

La funcionalidad de Sprints utiliza la tabla `sprints` existente en PostgreSQL.

Se incorporaron operaciones para:

- Crear Sprints.
- Listar Sprints de un proyecto.
- Consultar el detalle de un Sprint.
- Modificar un Sprint.
- Eliminar un Sprint.
- Asignar Work Items a un Sprint.
- Devolver Work Items al Backlog.

Los estados disponibles para un Sprint son:

- `PLANNED`
- `ACTIVE`
- `COMPLETED`
- `CANCELLED`

La relación entre un Work Item y un Sprint se realiza mediante el campo `sprint_id`.

```text
Work Item
    |
    |-- sprint_id = UUID -> pertenece a un Sprint
    |
    `-- sprint_id = NULL -> pertenece al Backlog
```

Antes de realizar una asignación, se valida que el Sprint exista y pertenezca al mismo proyecto que el Work Item.

También se incorporó una validación de fechas para impedir que la fecha de término del Sprint sea anterior a su fecha de inicio.

---

## Gestión de Épicas

Las Épicas no utilizan una tabla independiente.

En su lugar, se reutiliza la tabla `work_items`, donde una Épica corresponde a:

```text
type = 'EPIC'
```

Por lo tanto, la estructura general de elementos de trabajo continúa siendo:

```text
work_items
|-- EPIC
|-- STORY
|-- TASK
`-- BUG
```

Se incorporaron operaciones para:

- Crear Épicas.
- Listar Épicas.
- Consultar el detalle de una Épica.
- Editar Épicas.
- Archivar Épicas.
- Asociar Work Items a una Épica.
- Quitar Work Items de una Épica.

La asociación con una Épica utiliza el campo `parent_id`.

```text
Épica
  |
  |-- Historia
  |-- Tarea
  `-- Bug
```

Antes de crear una asociación se valida que:

- La Épica exista.
- La Épica pertenezca al mismo proyecto.
- El elemento padre corresponda a un Work Item de tipo `EPIC`.
- El Work Item a asociar no sea una Épica.

También es posible eliminar la asociación enviando:

```json
{
  "epicId": null
}
```

---

# Endpoints incorporados

## Sprints

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/projects/:id/sprints` | Lista los Sprints de un proyecto |
| `GET` | `/api/projects/:id/sprints/:sprintId` | Obtiene el detalle de un Sprint |
| `POST` | `/api/projects/:id/sprints` | Crea un Sprint |
| `PUT` | `/api/projects/:id/sprints/:sprintId` | Modifica un Sprint |
| `DELETE` | `/api/projects/:id/sprints/:sprintId` | Elimina un Sprint |
| `PATCH` | `/api/projects/:id/work-items/:itemId/sprint` | Asigna un Work Item a un Sprint o lo devuelve al Backlog |

## Épicas

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/projects/:id/epics` | Lista las Épicas de un proyecto |
| `GET` | `/api/projects/:id/epics/:epicId` | Obtiene el detalle de una Épica |
| `POST` | `/api/projects/:id/epics` | Crea una Épica |
| `PUT` | `/api/projects/:id/epics/:epicId` | Edita una Épica |
| `DELETE` | `/api/projects/:id/epics/:epicId` | Archiva una Épica |
| `PATCH` | `/api/projects/:id/work-items/:itemId/epic` | Asocia o quita un Work Item de una Épica |

---

# Estrategia de pruebas

Para las nuevas funcionalidades se implementaron pruebas en dos niveles:

1. Pruebas unitarias.
2. Pruebas de integración.

---

## Pruebas unitarias

Las pruebas unitarias utilizan **Jest** y validan los controllers de manera aislada.

Los repositories reales son reemplazados por mocks, evitando conexiones con PostgreSQL.

El flujo evaluado es:

```text
Request simulado
      |
      v
Controller
      |
      v
Repository mockeado
      |
      v
Response simulada
```

Estas pruebas permiten comprobar principalmente:

- Validaciones.
- Códigos HTTP.
- Comportamiento del controller.
- Llamadas realizadas al repository.
- Manejo de datos incorrectos.
- Manejo de recursos inexistentes.

Para los mocks se utiliza `jest.mock()` junto con `jest.MockedFunction`, manteniendo compatibilidad con TypeScript y con la configuración actual de Jest.

---

# Cobertura de pruebas unitarias

## Sprint Controller

| Test | Qué aborda | Resultado esperado |
|---|---|---|
| Crear un Sprint válido | Verifica que un Sprint con datos correctos sea enviado al repository | `201 Created` |
| Rechazar Sprint sin nombre | Valida que el nombre sea obligatorio | `400 Bad Request` |
| Rechazar fecha final anterior al inicio | Verifica consistencia de fechas | `400 Bad Request` |
| Asignar Work Item a Sprint del mismo proyecto | Verifica la asociación correcta entre Work Item y Sprint | `200 OK` |
| Rechazar Sprint perteneciente a otro proyecto | Impide asociaciones entre proyectos diferentes | `400 Bad Request` |

## Epic Controller

| Test | Qué aborda | Resultado esperado |
|---|---|---|
| Asignar correctamente un Work Item a una Épica | Verifica la asociación mediante `parent_id` | `200 OK` |
| Rechazar Épica que no pertenece al proyecto | Evita asociaciones entre proyectos distintos | `400 Bad Request` |
| Quitar un Work Item de una Épica | Verifica que `epicId = null` elimine la asociación | `200 OK` |
| Work Item inexistente | Verifica el manejo de un recurso inexistente | `404 Not Found` |

---

# Pruebas de integración

Las pruebas de integración utilizan:

```text
Jest + Supertest + PostgreSQL de pruebas
```

En este nivel se ejecuta el flujo real de la aplicación:

```text
Supertest
   |
   v
Express
   |
   v
Route
   |
   v
Controller
   |
   v
Repository
   |
   v
PostgreSQL de pruebas
```

A diferencia de las pruebas unitarias, aquí no se utilizan mocks del repository.

Esto permite verificar que funcionen correctamente en conjunto:

- Las rutas.
- Los controllers.
- Los repositories.
- Las consultas SQL.
- Las relaciones entre entidades.
- Las restricciones de PostgreSQL.

La base de integración se encuentra aislada de la base de desarrollo.

Antes de las pruebas se preparan datos conocidos, reduciendo la dependencia del estado previo de la base de datos.

---

# Cobertura de pruebas de integración

## Sprints

| Test | Qué aborda | Componentes involucrados |
|---|---|---|
| Crear un Sprint | Verifica el `POST`, la inserción SQL y la respuesta de la API | Express + Controller + Repository + PostgreSQL |
| Rechazar fechas inválidas | Comprueba que no se persistan fechas inconsistentes | Controller + API |
| Listar Sprints | Verifica la recuperación de Sprints almacenados | API + Repository + PostgreSQL |
| Asignar tarea a Sprint | Comprueba la actualización real de `work_items.sprint_id` | API + Repository + PostgreSQL |
| Devolver tarea al Backlog | Comprueba que `sprint_id` pueda volver a `NULL` | API + Repository + PostgreSQL |

## Épicas

| Test | Qué aborda | Componentes involucrados |
|---|---|---|
| Crear una Épica | Verifica la creación de un Work Item con `type = 'EPIC'` | API + Repository + PostgreSQL |
| Listar solamente Épicas | Comprueba que se filtren correctamente los Work Items por tipo | Repository + PostgreSQL |
| Asignar tarea a Épica | Comprueba la actualización real de `parent_id` | API + Repository + PostgreSQL |
| Quitar tarea de una Épica | Verifica la actualización de `parent_id` a `NULL` | API + Repository + PostgreSQL |
| Rechazar Épica inexistente | Verifica que no se genere una asociación inválida | Controller + Repository + PostgreSQL |

---

# Consideraciones de implementación

Se mantuvo la estructura de rutas existente en el proyecto utilizando `:id` como identificador del proyecto.

Las nuevas rutas de asociación fueron agregadas al router de Work Items:

```text
PATCH /api/projects/:id/work-items/:itemId/sprint

PATCH /api/projects/:id/work-items/:itemId/epic
```

Esto permite mantener compatibilidad con las rutas previamente implementadas.

También se mantuvo la separación de responsabilidades:

```text
Route
  |
  v
Controller
  |
  v
Repository
  |
  v
PostgreSQL
```

Los controllers se encargan de las validaciones y de generar las respuestas HTTP, mientras que los repositories contienen las operaciones de acceso a la base de datos.

---

# Resultado

Con estos cambios, el backend incorpora soporte para dos nuevas funcionalidades principales:

- Gestión de Sprints.
- Gestión de Épicas.

Las pruebas unitarias permiten validar la lógica de los controllers de manera aislada, mientras que las pruebas de integración comprueban el funcionamiento real de las nuevas funcionalidades junto con Express y PostgreSQL.

Como mejora posterior, se considera ampliar las pruebas para cubrir explícitamente el CRUD completo de Sprints y Épicas, incluyendo `GET` por identificador, `PUT` y `DELETE`.
