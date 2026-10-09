# Alcance implementado (CRUD)

## Descripción general

La **Entrega 1 de Mira** contempla la implementación de una primera versión funcional de la plataforma de gestión de proyectos, incluyendo frontend, backend, base de datos y pruebas automatizadas.

El alcance principal corresponde al desarrollo del módulo de **gestión de proyectos**, que permite crear, consultar, modificar, archivar y restaurar proyectos mediante una interfaz web conectada a una API REST.

La solución utiliza las siguientes tecnologías:

| Componente | Tecnologías |
|---|---|
| Frontend | React, TypeScript y Vite |
| Backend | Node.js, Express y TypeScript |
| Base de datos | PostgreSQL |
| Contenedores | Docker y Docker Compose |
| Pruebas | Jest, Supertest, Vitest, React Testing Library y Playwright |
| Integración continua | GitHub Actions |

---

## 1. CRUD de proyectos

La principal funcionalidad implementada corresponde a la administración de proyectos.

El sistema permite realizar las operaciones fundamentales de un CRUD (*Create, Read, Update, Delete*), utilizando archivado lógico en lugar de eliminación física.

| Operación | Funcionalidad | Endpoint | Estado |
|---|---|---|---|
| Create | Crear un nuevo proyecto | `POST /api/projects` | Implementado |
| Read | Listar proyectos | `GET /api/projects` | Implementado |
| Read | Consultar detalle de un proyecto | `GET /api/projects/:id` | Implementado |
| Update | Modificar información del proyecto | `PUT /api/projects/:id` | Implementado |
| Delete lógico | Archivar un proyecto | `DELETE /api/projects/:id` | Implementado |
| Restore | Restaurar un proyecto archivado | `PATCH /api/projects/:id/restore` | Implementado |
| Read | Listar proyectos archivados | `GET /api/projects?archived=true` | Implementado |

### 1.1. Crear proyectos

Se implementó un formulario que permite registrar proyectos en el sistema.

El usuario puede ingresar:

- Nombre del proyecto (obligatorio).
- Descripción del proyecto (opcional).

Al enviar el formulario, el frontend realiza una solicitud HTTP al backend para registrar el nuevo proyecto.

El flujo de creación es:

```text
Formulario de creación
          ↓
Validación de campos
          ↓
POST /api/projects
          ↓
Controlador del backend
          ↓
Repositorio de proyectos
          ↓
PostgreSQL
          ↓
Respuesta HTTP 201 Created
          ↓
Redirección al proyecto creado
```

La API valida los datos recibidos y almacena la información en PostgreSQL.

Una vez completada correctamente la operación, el frontend redirige al usuario hacia la página de detalle del proyecto.

**Archivos principales:**

```text
apps/web/src/pages/CreateProjectPage.tsx
apps/web/src/components/ProjectForm.tsx
apps/web/src/api/projects.ts

apps/api/src/controllers/project.controller.ts
apps/api/src/repositories/project.repository.ts
apps/api/src/routes/project.routes.ts
```

**Incidencias relacionadas:** PPDS-4 y PPDS-14.

---

### 1.2. Listar y buscar proyectos

Se implementó una página destinada a visualizar los proyectos registrados.

Esta permite:

- Consultar los proyectos disponibles mediante la API.
- Mostrar los proyectos en la interfaz web.
- Buscar proyectos.
- Acceder al detalle de un proyecto seleccionado.
- Identificar y acceder a los proyectos desde la navegación lateral.

La información se obtiene del endpoint:

```http
GET /api/projects
```

Para presentar los proyectos se utilizan componentes reutilizables, como `ProjectCard` y `ProjectAvatar`.

La gestión del estado compartido se apoya en React Context, mediante `ProjectsProvider`, permitiendo reutilizar la información de los proyectos en diferentes componentes de la interfaz.

**Archivos principales:**

```text
apps/web/src/pages/ProjectsPage.tsx
apps/web/src/components/ProjectCard.tsx
apps/web/src/components/ProjectAvatar.tsx
apps/web/src/context/ProjectsProvider.tsx
apps/web/src/context/projectsContext.ts
```

**Incidencia relacionada:** PPDS-5.

---

### 1.3. Visualizar el detalle de un proyecto

Se implementó una página de detalle para consultar la información de un proyecto específico.

El usuario puede acceder a esta vista mediante una ruta dinámica:

```text
/projects/:projectId
```

La información se consulta mediante:

```http
GET /api/projects/:id
```

Esta funcionalidad permite centralizar la información del proyecto seleccionado y servir como punto de partida para futuras funcionalidades asociadas, como tableros, incidencias y sprints.

**Archivos principales:**

```text
apps/web/src/pages/ProjectDetailPage.tsx
apps/web/src/components/ProjectDetails.tsx
```

---

### 1.4. Editar proyectos

Se implementó la modificación de la información de proyectos existentes.

El usuario puede actualizar los datos editables del proyecto mediante la interfaz web.

El frontend envía la información al backend utilizando:

```http
PUT /api/projects/:id
```

La API procesa la solicitud y actualiza el registro correspondiente en PostgreSQL.

Esta funcionalidad reutiliza componentes de formularios, evitando duplicar la lógica de presentación y captura de datos.

**Archivos relacionados:**

```text
apps/web/src/components/ProjectForm.tsx
apps/web/src/pages/ProjectDetailPage.tsx
apps/api/src/controllers/project.controller.ts
```

---

### 1.5. Archivar proyectos

Para la operación de eliminación se adoptó el enfoque de **borrado lógico (*soft delete*)**.

Esto significa que los proyectos no se eliminan físicamente de la base de datos, sino que se marcan como archivados.

La operación se realiza mediante:

```http
DELETE /api/projects/:id
```

Este comportamiento permite conservar la información del proyecto y recuperarla posteriormente.

Se incorporó un componente reutilizable de confirmación (`ConfirmDialog`) para apoyar las operaciones que requieren una confirmación explícita del usuario.

**Archivos relacionados:**

```text
apps/web/src/components/ConfirmDialog.tsx
apps/web/src/pages/ProjectDetailPage.tsx
```

---

### 1.6. Consultar y restaurar proyectos archivados

Como complemento al archivado lógico, se implementó la recuperación de proyectos archivados.

Para consultar los proyectos archivados se utiliza:

```http
GET /api/projects?archived=true
```

Para restaurar un proyecto:

```http
PATCH /api/projects/:id/restore
```

Estas operaciones permiten mantener un historial de proyectos sin necesidad de eliminar permanentemente su información.

---

## 2. Gestión de usuarios y autenticación

Además del módulo principal de proyectos, se implementaron funcionalidades iniciales de administración de usuarios y autenticación en el backend.

### 2.1. CRUD de usuarios

La API dispone de operaciones para administrar usuarios:

| Método | Endpoint | Funcionalidad |
|---|---|---|
| GET | `/api/users` | Listar usuarios |
| GET | `/api/users/:id` | Consultar un usuario |
| POST | `/api/users` | Registrar un usuario |
| PUT | `/api/users/:id` | Actualizar un usuario |
| DELETE | `/api/users/:id` | Desactivar un usuario |

La operación de eliminación corresponde a la desactivación del usuario, permitiendo conservar su información dentro de la base de datos.

### 2.2. Inicio de sesión

Se incorporó el endpoint:

```http
POST /api/auth/login
```

Este permite realizar la validación de las credenciales de un usuario.

Para el almacenamiento de contraseñas se utiliza un mecanismo de hash basado en `scrypt`, evitando almacenar contraseñas en texto plano.

La implementación corresponde a una funcionalidad del backend. No implica que la primera entrega incluya un sistema completo de sesiones, autorización por roles o una interfaz de autenticación terminada.

**Archivos principales:**

```text
apps/api/src/controllers/auth.controller.ts
apps/api/src/routes/auth.routes.ts
apps/api/src/utils/password.ts
apps/api/src/utils/uuid.ts
```

---

## 3. Interfaz web implementada

Se desarrolló una estructura base de navegación para la plataforma.

La interfaz incluye:

- Layout principal compartido entre páginas.
- Barra lateral de navegación.
- Acceso a los proyectos disponibles.
- Botón para crear nuevos proyectos.
- Páginas para listado, creación y detalle de proyectos.
- Formularios reutilizables.
- Diálogos de confirmación.
- Componentes para representar visualmente los proyectos.
- Adaptación de la navegación a dispositivos móviles.

La aplicación utiliza React Router para gestionar las diferentes vistas.

Las rutas principales del módulo son:

```text
/projects
/projects/new
/projects/:projectId
```

La estructura permite incorporar nuevas páginas sin modificar significativamente la navegación principal.

**Archivos principales:**

```text
apps/web/src/
├── components/
├── context/
├── layout/
│   └── Layout.tsx
├── pages/
│   ├── CreateProjectPage.tsx
│   ├── ProjectDetailPage.tsx
│   └── ProjectsPage.tsx
└── main.tsx
```

---

## 4. Backend y persistencia

Se implementó una API REST utilizando Express y TypeScript.

El backend sigue una organización por capas, separando:

- **Routes:** definición de endpoints.
- **Controllers:** procesamiento de solicitudes y respuestas HTTP.
- **Repositories:** acceso a PostgreSQL.
- **Config:** configuración del entorno y conexión a la base de datos.
- **Utils:** funciones reutilizables, como el manejo de contraseñas e identificadores UUID.

Los datos se almacenan en PostgreSQL mediante el modelo definido en:

```text
apps/api/bd/schema.sql
```

También se dispone de un archivo de datos iniciales:

```text
apps/api/bd/seed.sql
```

Se implementó configuración de variables de entorno para las conexiones y el origen permitido mediante CORS.

Esta infraestructura proporciona la base necesaria para extender el sistema con nuevas entidades y funcionalidades.

---

## 5. Pruebas automatizadas implementadas

Para verificar el funcionamiento de las funcionalidades desarrolladas, se incorporaron pruebas automatizadas en diferentes niveles.

| Tipo | Herramientas | Alcance |
|---|---|---|
| Unitarias | Jest | Funciones y lógica aislada del backend |
| Integración | Jest, Supertest y PostgreSQL | Endpoints y persistencia de datos |
| Componentes | Vitest y React Testing Library | Comportamiento de la interfaz |
| End-to-End | Playwright | Flujo completo desde el navegador |

Los archivos de pruebas se distribuyen de la siguiente forma:

```text
apps/api/tests/
├── unit/
│   ├── auth.controller.test.ts
│   ├── password.test.ts
│   └── uuid.test.ts
└── integration/
    ├── auth.test.ts
    ├── health.test.ts
    ├── project.test.ts
    └── user.test.ts

apps/web/src/
├── layout/
│   └── Layout.test.tsx
└── pages/
    ├── CreateProjectPage.test.tsx
    ├── ProjectDetailPage.test.tsx
    └── ProjectsPage.test.tsx

tests/e2e/
├── create-project.spec.ts
├── edit-archive-project.spec.ts
├── smoke.spec.ts
└── view-projects.spec.ts
```

Las pruebas E2E incluyen escenarios relacionados con:

- Disponibilidad del frontend y la API.
- Creación de proyectos.
- Visualización de proyectos.
- Edición y archivado de proyectos.

Además, se configuró una base de datos exclusiva para pruebas de integración mediante `compose.test.yml`, evitando interferir con los datos del entorno de desarrollo.

---

## 6. Infraestructura e integración continua

La primera entrega incluye la configuración del entorno de ejecución y del proceso de integración continua.

### Docker

Se utilizan contenedores para ejecutar:

- Frontend React.
- Backend Express.
- PostgreSQL.

La configuración principal se encuentra en:

```text
compose.yml
```

La base de datos destinada a las pruebas de integración se configura mediante:

```text
compose.test.yml
```

### GitHub Actions

Se configuró un pipeline de integración continua mediante:

```text
.github/workflows/ci.yml
```

Este ejecuta verificaciones de:

1. Lint.
2. Type check.
3. Pruebas unitarias y de componentes.
4. Compilación del sistema.
5. Pruebas de integración.
6. Pruebas End-to-End.

Las verificaciones se ejecutan automáticamente con los eventos configurados para las ramas `develop` y `main`.

También se incorporaron documentación de instalación, instrucciones de ejecución y una plantilla de Pull Request.

---

## 7. Funcionalidades fuera del alcance de la Entrega 1

Aunque Mira está orientada a la gestión de proyectos mediante metodologías Scrum y Kanban, esta primera entrega se concentra principalmente en la administración de proyectos y la infraestructura base.

No se consideran funcionalidades completas y validadas dentro del alcance descrito:

- Tablero Kanban interactivo con gestión de estados.
- CRUD completo de incidencias desde la interfaz web.
- Gestión integral de sprints.
- Asignación y seguimiento de tareas.
- Control de permisos y roles de usuario.
- Gestión avanzada de sesiones y autenticación en el frontend.

Algunos módulos relacionados pueden disponer de rutas, controladores o estructuras iniciales en el repositorio, pero su presencia no implica que constituyan funcionalidades terminadas.

Estas capacidades podrán incorporarse y ampliarse en las siguientes entregas.

---

## 8. Resumen del alcance

| Módulo | Alcance entregado |
|---|---|
| Proyectos | CRUD con archivado lógico y restauración |
| Búsqueda | Consulta y búsqueda de proyectos |
| Interfaz web | Navegación, formularios, vistas y componentes reutilizables |
| Usuarios | CRUD de usuarios en la API |
| Autenticación | Endpoint inicial de inicio de sesión |
| Persistencia | PostgreSQL con esquema y datos iniciales |
| Pruebas | Unitarias, integración, componentes y E2E |
| Infraestructura | Docker y configuración de entornos |
| CI | GitHub Actions con verificaciones automatizadas |

## Conclusión

La **Entrega 1 de Mira** establece una primera versión funcional y verificable del sistema, cuyo principal resultado es la implementación del **CRUD de proyectos**, desde su interfaz de usuario hasta su persistencia en PostgreSQL.

Adicionalmente, incorpora las bases de administración de usuarios, autenticación, pruebas automatizadas e integración continua.

Esta entrega proporciona una estructura técnica sobre la cual podrán desarrollarse las funcionalidades de gestión de incidencias, tableros Kanban y planificación de sprints consideradas para futuras iteraciones del proyecto.