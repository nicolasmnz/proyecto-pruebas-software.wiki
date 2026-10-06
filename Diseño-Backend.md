## Arquitectura del Backend

### Enfoque seleccionado

Para el backend de **Mira** se decidió utilizar una **arquitectura en capas (Layered Architecture)**, complementada con el patrón **Repository** para separar el acceso a datos de la lógica principal de la aplicación.

La estructura general del backend sigue el flujo:

```text
Cliente / Frontend
        ↓
      Routes
        ↓
   Controllers
        ↓
     Services
        ↓
  Repositories
        ↓
   PostgreSQL
```

Este enfoque permite separar responsabilidades, facilitar el mantenimiento del código y simplificar la creación de pruebas automatizadas.

---

## Capas principales

### Routes

La capa de rutas define los endpoints disponibles en la API y asocia cada ruta con su controlador correspondiente.

Por ejemplo:

```text
GET    /api/projects
GET    /api/projects/:id
POST   /api/projects
PUT    /api/projects/:id
DELETE /api/projects/:id
```

Su responsabilidad principal es definir cómo se accede a cada recurso de la aplicación.

---

### Controllers

Los controladores reciben las solicitudes HTTP provenientes de las rutas.

Sus principales responsabilidades son:

- Leer parámetros, query params y body.
- Realizar validaciones básicas de entrada.
- Invocar la lógica correspondiente.
- Devolver respuestas HTTP.
- Definir códigos de estado como `200`, `201`, `400`, `404` o `500`.

Los controladores no deben contener consultas SQL directamente.

---

### Services

La capa de servicios concentra la **lógica de negocio** de la aplicación.

Por ejemplo, puede validar reglas como:

- Un usuario debe pertenecer a un proyecto antes de ser asignado a una tarea.
- Un Sprint debe pertenecer al mismo proyecto que el elemento de trabajo.
- Solo ciertos roles pueden modificar un proyecto.
- No se deben realizar transiciones de estado inválidas.

Esta capa permite mantener las reglas de negocio separadas tanto de Express como de PostgreSQL.

---

### Repositories

La capa Repository se encarga exclusivamente del acceso a datos.

Aquí se implementan las consultas SQL necesarias para operaciones como:

```text
Crear un proyecto
Buscar un proyecto
Actualizar un proyecto
Listar tareas
Asignar un usuario
Obtener los Sprints de un proyecto
```

El resto de la aplicación no necesita conocer directamente cómo se realizan las consultas en PostgreSQL.

Esto facilita futuras modificaciones en la forma de persistencia sin afectar las capas superiores.

---

### Config

La carpeta `config` contiene configuraciones generales de infraestructura.

Por ejemplo:

```text
config/
└── database.ts
```

`database.ts` administra la conexión entre el backend y PostgreSQL utilizando el paquete `pg`.

Las credenciales y parámetros de conexión se obtienen desde variables de entorno.

---

### Types

La carpeta `types` contiene interfaces y tipos reutilizables de TypeScript.

Por ejemplo:

```text
types/
├── user.ts
├── project.ts
├── projectMember.ts
├── sprint.ts
├── workItem.ts
└── comment.ts
```

Estos archivos definen la estructura esperada de las entidades y datos utilizados en distintas capas del sistema.

Por ejemplo:

```ts
export interface Project {
    id: string;
    name: string;
    description: string | null;
    created_by: string;
    is_archived: boolean;
    created_at: Date;
    updated_at: Date;
}
```

El objetivo es mantener consistencia de tipos y reducir duplicación de definiciones dentro del backend.

---

## Estructura propuesta

```text
backend/
│
├── src/
│   ├── app.ts
│   ├── server.ts
│   │
│   ├── config/
│   │   └── database.ts
│   │
│   ├── routes/
│   │   ├── project.routes.ts
│   │   ├── user.routes.ts
│   │   ├── workItem.routes.ts
│   │   └── sprint.routes.ts
│   │
│   ├── controllers/
│   │   ├── project.controller.ts
│   │   ├── user.controller.ts
│   │   └── workItem.controller.ts
│   │
│   ├── services/
│   │   ├── project.service.ts
│   │   ├── user.service.ts
│   │   └── workItem.service.ts
│   │
│   ├── repositories/
│   │   ├── project.repository.ts
│   │   ├── user.repository.ts
│   │   └── workItem.repository.ts
│   │
│   ├── middleware/
│   │   └── error.middleware.ts
│   │
│   └── types/
│       ├── project.ts
│       ├── user.ts
│       └── workItem.ts
│
├── database/
│   ├── schema.sql
│   └── seed.sql
│
└── tests/
```

---

## Separación entre `app.ts` y `server.ts`

Se decidió mantener separados los archivos `app.ts` y `server.ts`.

### `app.ts`

Contiene la configuración de Express:

- Middlewares.
- Rutas.
- Parseo de JSON.
- Configuración general de la API.

### `server.ts`

Se encarga de:

- Comprobar la conexión con PostgreSQL.
- Iniciar el servidor HTTP.
- Definir el puerto de ejecución.

Esta separación facilita las pruebas automatizadas, ya que Jest puede importar directamente `app.ts` sin necesidad de levantar un servidor completo.

---

## Integración con Docker

El backend y PostgreSQL se ejecutan en contenedores separados.

La comunicación se realiza aproximadamente de la siguiente forma:

```text
Frontend
   ↓
Backend
Node.js + Express
   ↓
pg
   ↓
PostgreSQL
```

El paquete `pg` forma parte de las dependencias del backend y permite establecer la conexión con PostgreSQL.

Docker se utiliza para mantener un entorno reproducible y consistente entre los integrantes del equipo.

---

## Ventajas de la arquitectura seleccionada

La arquitectura en capas fue seleccionada principalmente porque permite:

- Separar responsabilidades claramente.
- Mantener el código organizado.
- Evitar consultas SQL dentro de los controladores.
- Centralizar las reglas de negocio.
- Facilitar pruebas unitarias e integración.
- Reducir acoplamiento entre componentes.
- Facilitar futuras modificaciones.
- Escalar progresivamente el backend sin necesidad de rediseñarlo completamente.

Además, se adapta bien al stack utilizado en Mira:

```text
TypeScript
Node.js
Express
PostgreSQL
Jest
Docker
```

---

## Flujo de una solicitud

Como ejemplo, una solicitud para crear un proyecto sigue aproximadamente este flujo:

```text
POST /api/projects
        ↓
project.routes.ts
        ↓
project.controller.ts
        ↓
project.service.ts
        ↓
project.repository.ts
        ↓
PostgreSQL
```

La respuesta recorre el camino inverso hasta llegar nuevamente al cliente.
---

## Test ejecutados

Para confirmar el correcto funcionamiento del backend se diseñaron distints casos de pruebas, para ejecutarlos es necesario tener los contenedores corriendo, la baase de datos correctamente configurada y ejecutar el siguiente comando:

```
docker compose exec api npm test 
```