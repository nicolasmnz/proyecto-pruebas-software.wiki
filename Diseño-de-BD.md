## Diseño de Base de Datos

### Objetivo

La base de datos de **Mira** fue diseñada utilizando **PostgreSQL**, considerando los requerimientos actuales del MVP y dejando preparada la estructura para futuras funcionalidades como gestión de Sprints, backlog, historial de cambios, comentarios y pruebas automatizadas.

El diseño busca mantener una estructura simple, normalizada y extensible, evitando crear tablas innecesarias para funcionalidades que comparten información.

---

## Decisiones de diseño

### PostgreSQL como sistema gestor

Se seleccionó PostgreSQL debido a que el dominio de la aplicación presenta relaciones claras entre usuarios, proyectos, miembros, tareas y Sprints.

La aplicación utiliza un modelo relacional que facilita:

- Integridad referencial mediante claves foráneas.
- Restricciones sobre estados y tipos de elementos.
- Consultas por proyectos, usuarios, estados y prioridades.
- Persistencia de datos.
- Integración con Node.js y Express.
- Creación de una base independiente para pruebas automatizadas.

---

### Identificadores UUID

Las tablas principales utilizan identificadores de tipo `UUID` en lugar de identificadores numéricos secuenciales.

Los UUID son generados automáticamente mediante:

```sql
gen_random_uuid()
```

utilizando la extensión `pgcrypto` de PostgreSQL.

Esto permite utilizar identificadores únicos y facilita la eventual distribución o migración de información entre ambientes.

---

### Tabla única para elementos de trabajo

Se decidió utilizar una única tabla denominada:

```text
work_items
```

para representar los diferentes elementos administrados por Mira:

```text
EPIC
STORY
TASK
BUG
```

En lugar de mantener tablas independientes como:

```text
tasks
bugs
stories
epics
```

todos estos elementos comparten una misma estructura y se diferencian mediante el atributo `type`.

Esta decisión reduce duplicación y simplifica las operaciones CRUD, filtros y consultas del tablero.

---

### Jerarquía de elementos

Los elementos de trabajo pueden relacionarse entre ellos mediante:

```text
parent_id
```

que referencia nuevamente a `work_items`.

Esto permite representar estructuras como:

```text
EPIC
│
├── STORY
│   ├── TASK
│   └── TASK
│
└── STORY
    └── BUG
```

Por lo tanto, la estructura puede evolucionar sin necesidad de agregar nuevas tablas para manejar dependencias jerárquicas simples.

---

### Backlog y Sprints

No se creó una tabla independiente para el backlog.

Un elemento de trabajo pertenece al backlog cuando:

```text
sprint_id = NULL
```

Mientras que un elemento asignado a un Sprint contiene el identificador correspondiente:

```text
sprint_id = <UUID del Sprint>
```

Esto permite administrar backlog y Sprints utilizando la misma tabla `work_items`.

---

### Estados Kanban

Inicialmente el sistema considera tres estados principales:

```text
TODO
IN_PROGRESS
DONE
```

Estos estados permiten construir el tablero Kanban inicial.

Además, cada elemento posee un campo:

```text
position
```

que permite mantener el orden de los elementos dentro de cada columna, especialmente para implementar posteriormente funcionalidades de arrastrar y soltar.

---

### Roles por proyecto

Los roles no se almacenan directamente en la tabla `users`.

Esto se debe a que un mismo usuario puede poseer diferentes roles dependiendo del proyecto al que pertenece.

Por ejemplo:

```text
Usuario A
├── Proyecto 1 → OWNER
└── Proyecto 2 → MEMBER
```

Por esta razón, los roles se administran mediante la tabla:

```text
project_members
```

Los roles definidos inicialmente son:

```text
OWNER
ADMIN
MEMBER
VIEWER
```

---

### Eliminación lógica

Para usuarios y proyectos se decidió favorecer la desactivación o archivado por sobre la eliminación física.

Los usuarios poseen:

```text
is_active
```

y los proyectos:

```text
is_archived
```

Esto permite mantener referencias históricas y evita eliminar accidentalmente información relacionada con actividades anteriores.

---

### Historial y trazabilidad

Se incluyó una tabla:

```text
activity_logs
```

para almacenar cambios relevantes dentro de los proyectos.

Por ejemplo:

```text
TODO → IN_PROGRESS
MEDIUM → HIGH
Usuario sin asignar → Usuario A
```

Cada registro puede almacenar:

- Usuario que realizó la acción.
- Proyecto relacionado.
- Elemento afectado.
- Acción realizada.
- Campo modificado.
- Valor anterior.
- Valor nuevo.
- Fecha del cambio.

Esto permite implementar posteriormente una vista de actividad o historial dentro de Mira.

---

## Tablas principales

### `users`

Almacena los usuarios registrados en la plataforma.

Principales campos:

```text
id
name
email
password_hash
is_active
created_at
updated_at
```

El correo electrónico es único.

Las contraseñas no se almacenan directamente, sino mediante su hash.

---

### `projects`

Representa los proyectos administrados dentro de Mira.

Principales campos:

```text
id
name
description
created_by
is_archived
created_at
updated_at
```

Cada proyecto posee un usuario creador.

---

### `project_members`

Representa la relación entre usuarios y proyectos.

Principales campos:

```text
id
project_id
user_id
role
joined_at
```

Existe una restricción:

```text
UNIQUE(project_id, user_id)
```

que evita agregar al mismo usuario más de una vez dentro del mismo proyecto.

---

### `sprints`

Permite administrar los ciclos de trabajo Scrum.

Principales campos:

```text
id
project_id
name
goal
status
start_date
end_date
created_at
updated_at
```

Estados disponibles:

```text
PLANNED
ACTIVE
COMPLETED
CANCELLED
```

Además, se valida que la fecha de término no sea anterior a la fecha de inicio.

---

### `work_items`

Es la entidad central de la aplicación y representa las tareas y demás elementos de trabajo.

Principales campos:

```text
id
project_id
sprint_id
parent_id
created_by
assignee_id
type
title
description
status
priority
estimate
position
due_date
created_at
updated_at
```

Tipos disponibles:

```text
EPIC
STORY
TASK
BUG
```

Estados:

```text
TODO
IN_PROGRESS
DONE
```

Prioridades:

```text
LOW
MEDIUM
HIGH
CRITICAL
```

El responsable (`assignee_id`) es opcional, permitiendo mantener elementos todavía no asignados.

---

### `comments`

Permite que los usuarios agreguen comentarios a los elementos de trabajo.

Principales campos:

```text
id
work_item_id
user_id
content
created_at
updated_at
```

Cada comentario pertenece a un usuario y a un elemento de trabajo.

---

### `activity_logs`

Registra acciones relevantes realizadas dentro de un proyecto.

Principales campos:

```text
id
project_id
work_item_id
user_id
action
field_name
old_value
new_value
created_at
```

Permite mantener trazabilidad sobre modificaciones y movimientos realizados en el sistema.

---

### `refresh_tokens`

Se definió además una tabla opcional para soportar autenticación basada en JWT con Refresh Tokens.

Principales campos:

```text
id
user_id
token_hash
expires_at
revoked_at
created_at
```

En caso de utilizarla, se almacenará únicamente el hash del token y no el token original.

---

## Relaciones principales

El modelo posee las siguientes relaciones:

```text
User 1:N Projects creados

User N:M Projects
        mediante ProjectMembers

Project 1:N ProjectMembers

Project 1:N Sprints

Project 1:N WorkItems

Sprint 1:N WorkItems

User 1:N WorkItems creados

User 1:N WorkItems asignados

WorkItem 1:N WorkItems hijos

WorkItem 1:N Comments

User 1:N Comments

Project 1:N ActivityLogs

WorkItem 1:N ActivityLogs
```

De forma simplificada:

```text
USERS
  │
  ├────────────── PROJECTS
  │                   │
  │                   ├──── SPRINTS
  │                   │        │
  │                   │        │
  │                   └──── WORK_ITEMS
  │                           │
  │                           ├──── COMMENTS
  │                           │
  │                           └──── ACTIVITY_LOGS
  │
  └──── PROJECT_MEMBERS ───── PROJECTS
```

---

## Restricciones de integridad

El esquema incluye diferentes restricciones para mantener consistencia en los datos.

Entre ellas:

```text
email único por usuario
```

```text
un usuario solo puede aparecer una vez por proyecto
```

```text
estimate >= 0
```

```text
position >= 0
```

```text
end_date >= start_date
```

Además, los tipos, estados, prioridades y roles poseen valores permitidos definidos mediante restricciones `CHECK`.

---

## Índices

Se definieron índices para las consultas que serán frecuentes dentro del sistema.

Por ejemplo:

```text
work_items.project_id
work_items.sprint_id
work_items.assignee_id
work_items.status
work_items.type
work_items.priority
```

También existe un índice compuesto:

```text
(project_id, status, position)
```

orientado a mejorar la carga del tablero Kanban.

Para el backlog se utiliza un índice parcial sobre elementos donde:

```text
sprint_id IS NULL
```

---

## Actualización automática de fechas

Las tablas que poseen `updated_at` utilizan triggers de PostgreSQL para actualizar automáticamente este campo cada vez que se modifica un registro.

De esta forma, el backend no necesita establecer manualmente la fecha de actualización en cada operación.

---

## Consideraciones para pruebas

Se utilizarán bases de datos separadas para desarrollo y testing.

Por ejemplo:

```text
mira_dev
mira_test
```

Esto permite que las pruebas ejecutadas mediante Jest y posteriormente las pruebas E2E no modifiquen los datos utilizados durante el desarrollo.

Los tests podrán crear, modificar y eliminar información en un ambiente controlado.

---

## Reglas que serán validadas por el backend

Algunas reglas de negocio no quedan únicamente bajo responsabilidad de PostgreSQL y serán verificadas en Node.js/Express.

Entre ellas:

1. Un Sprint asignado a un elemento debe pertenecer al mismo proyecto que el elemento.

2. El usuario asignado a un elemento debe pertenecer al proyecto.

3. Solo usuarios con permisos suficientes podrán modificar o eliminar determinados recursos.

4. La creación y transición de estados deberá respetar las reglas definidas para cada proyecto.

Estas reglas podrán ser además verificadas mediante pruebas automatizadas con Jest.
