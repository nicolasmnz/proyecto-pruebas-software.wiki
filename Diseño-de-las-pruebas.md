## Arquitectura y diseño de pruebas de software
### Enfoque Seleccionado

Para el proyecto Mira se decidió implementar una estrategia de pruebas automatizadas por niveles, con el objetivo de verificar tanto el funcionamiento individual de los componentes como la integración entre las distintas partes de la aplicación.

Se seleccionaron tres herramientas principales:

- Vitest + React Testing Library: pruebas de componentes del frontend.

- Jest + Supertest: pruebas unitarias e integración del backend.

- Playwright: pruebas End-to-End (E2E) del sistema completo.

La estrategia general sigue el siguiente esquema:
```
                GitHub Actions
                      |
             Verificaciones de CI
                      |
         +------------+------------+
         |            |            |
     Componentes  Integración     E2E
         |            |            |
       Vitest       Jest       Playwright
     React Testing  Supertest      |
       Library        |         Navegador
         |         Express          |
      Componentes      |        Frontend
       de React    PostgreSQL       |
         |         de pruebas       API
      API simulada                   |
                                PostgreSQL
```
Cada nivel permite detectar diferentes tipos de errores y aporta una cobertura complementaria.

Este enfoque busca identificar los problemas lo antes posible, reducir la necesidad de pruebas manuales repetitivas y facilitar la incorporación de nuevas funcionalidades.

## Niveles de las pruebas
### Pruebas unitarias
Las pruebas unitarias tienen como objetivo comprobar el comportamiento de funciones o unidades de código de forma aislada.

Permiten validar aspectos como:
- Funciones de validación.
- Transformaciones de datos.
- Reglas de negocio.
- Manejo de condiciones y errores.
- Resultados esperados para distintas entradas.

Para el backend se seleccionó **Jest** como framework de pruebas.

**Pruebas implementadas**: 
| Archivo | Qué prueba |
| --- | --- |
| `apps/api/tests/unit/auth.controller.test.ts` | Controlador de login: 400 sin credenciales, 401 si el usuario no existe o la contraseña es incorrecta, 403 si está desactivado y 200 sin exponer el hash |
| `apps/api/tests/unit/password.test.ts` | Utilidad de contraseñas: el hash no guarda texto plano, usa sal distinta en cada llamada y `verifyPassword` acepta o rechaza según corresponda |
| `apps/api/tests/unit/uuid.test.ts` | `isUuid`: acepta UUID válidos (incluidas mayúsculas) y rechaza formatos incorrectos, vacíos o demasiado largos |


Esto permite agregar nuevas pruebas a medida que se implementen reglas de negocio independientes.

### Pruebas de componentes del frontend
Para el frontend se decidió utilizar **Vitest** junto con **React Testing Library**.

Estas pruebas verifican el comportamiento de los componentes desde la perspectiva del usuario, sin necesidad de levantar el backend ni una base de datos.

Su funcionamiento general es:
```
Vitest
   |
React Testing Library
   |
Componente React
   |
Interacciones simuladas
   |
API simulada (mock)
   |
Validación del resultado
```

Se busca comprobar que los componentes:

* Rendericen correctamente sus elementos.

* Permitan ingresar información.

* Respondan a las interacciones.

* Ejecuten las operaciones esperadas.

* Informen adecuadamente los errores.

* Realicen la navegación correspondiente.

**Pruebas implementadas**: 
| Archivo | Qué prueba |
| --- | --- |
| `apps/web/src/components/BoardProgress.test.tsx` | Barra de progreso del tablero: tareas, puntos y porcentaje, con respaldo por tareas si nadie estimó |
| `apps/web/src/layout/Layout.test.tsx` | Barra lateral: proyectos recientes, botón Nuevo proyecto, menú móvil, carpeta Archivados y enlaces activos |
| `apps/web/src/pages/CreateProjectPage.test.tsx` | Crear proyecto: formulario, envío y redirección, cancelar, error de la API y nombre solo con espacios |
| `apps/web/src/pages/ProjectsPage.test.tsx` | Listado: carga, vacío, error con reintento, búsqueda sin tildes ni mayúsculas, búsqueda desde la URL y pestañas de activos y archivados |
| `apps/web/src/pages/ProjectDetailPage.test.tsx` | Detalle del proyecto: carga, 404, error, edición, archivado con diálogo accesible (Escape y foco) y restauración |
| `apps/web/src/pages/BoardPage.test.tsx` | Tablero Kanban: columnas e identificadores, crear, mover (arrastre y selector), reordenar, archivar, ficha de tarea (ver, editar, eliminar), filtros, límites, puntos por columna y progreso. Cubre errores de la API y proyectos archivados de solo lectura |
| `apps/web/src/utils/boardFilters.test.ts` | Filtrado del tablero: búsqueda por título o `#número`, filtros de tipo, prioridad y responsable, y combinación de criterios |
| `apps/web/src/utils/format.test.ts` | `formatDueDate`: la fecha límite no se corre de día por la zona horaria |

### Pruebas de integración del backend

Las pruebas de integración verifican el funcionamiento conjunto de distintos módulos del backend y su interacción con PostgreSQL.

Para este propósito se seleccionaron Jest y Supertest.

A diferencia de las pruebas unitarias, estas utilizan una base de datos real, pero separada del entorno de desarrollo.

El flujo general es:
```
Jest
  |
Supertest
  |
Express (app.ts)
  |
Routes
  |
Controllers
  |
Repositories
  |
PostgreSQL de pruebas
```

Una ventaja importante es que **Supertest permite importar directamente app.ts**, por lo que no es necesario iniciar el servidor HTTP mediante server.ts.

Esto permite ejecutar las solicitudes y comprobar las respuestas de la API dentro del entorno de pruebas.

**Pruebas realizadas:**
| Archivo | Qué prueba |
| --- | --- |
| `apps/api/tests/integration/health.test.ts` | `GET /api/health` responde 200 |
| `apps/api/tests/integration/auth.test.ts` | Alta de usuario con contraseña hasheada y login: 200 con credenciales válidas y 401 con contraseña incorrecta |
| `apps/api/tests/integration/user.test.ts` | CRUD de usuarios: listar, obtener (200/404), crear y rechazar correo duplicado |
| `apps/api/tests/integration/project.test.ts` | Proyectos: listar, obtener (200/404, id que no es UUID), crear, editar, validar nombre (máx. 150), archivar y restaurar |
| `apps/api/tests/integration/board.test.ts` | Tablero Kanban: columnas y orden, numeración `#N` (incluye altas simultáneas), crear, mover, reordenar, archivar y restaurar (una y todas las de Hecho), ficha, edición con responsable, eliminar y límites de trabajo. Cubre validaciones, 404 y 409 en proyectos archivados |


## Aislamiento de la base de datos de pruebas
Para las pruebas de integración se decidió utilizar una base de datos PostgreSQL independiente, evitando modificar o eliminar información utilizada durante el desarrollo.

La separación se establece de la siguiente manera:
```
Entorno de desarrollo
       |
   compose.yml
       |
PostgreSQL desarrollo


Entorno de integración
       |
 compose.test.yml
       |
PostgreSQL pruebas
       |
proyecto_pruebas_test
```

La configuración del entorno de pruebas utiliza:
```
NODE_ENV=test

DB_HOST=127.0.0.1
DB_PORT=5434
DB_NAME=proyecto_pruebas_test
DB_USER=test_user
DB_PASSWORD=test_password
```

El contenedor de pruebas utiliza el puerto `5432` del equipo anfitrión y crea las tablas utilizando:
```
apps/api/bd/schema.sql
```
Para cargar las variables correspondientes se incorporó:
```
apps/api8/test/setup-env.cjs
```
Este archivo prepara el entorno antes de que Jest importe los módulos que utilizan la conexión a PostgreSQL.

## Pruebas End-to-End (E2E)
Para las pruebas E2E se seleccionó Playwright, ya que permite automatizar un navegador y simular las acciones de un usuario real.

A diferencia de las pruebas de componentes, las pruebas E2E utilizan el sistema completo:
```
Para las pruebas E2E se seleccionó Playwright, ya que permite automatizar un navegador y simular las acciones de un usuario real.

A diferencia de las pruebas de componentes, las pruebas E2E utilizan el sistema completo:
```
Playwright
    |
Chromium
    |
Frontend React
    |
HTTP / Fetch
    |
Backend Express
    |
PostgreSQL
```
El objetivo es comprobar que las diferentes partes de la aplicación funcionan correctamente cuando están conectadas.

**Casos implementados:**
| --- | --- |
| `tests/e2e/smoke.spec.ts` | La web y la API están disponibles |
| `tests/e2e/create-project.spec.ts` | El usuario crea un proyecto |
| `tests/e2e/view-projects.spec.ts` | La portada redirige al listado, búsqueda y detalle de un proyecto, y mensaje de proyecto inexistente |
| `tests/e2e/edit-archive-project.spec.ts` | Editar nombre y descripción, y archivar un proyecto, encontrarlo en Archivados y restaurarlo |
| `tests/e2e/view-kanban-board.spec.ts` | Tablero Kanban de extremo a extremo: abrirlo desde el detalle, crear, mover, archivar y restaurar, ficha (editar, asignar y eliminar), buscar, reordenar, definir un límite, puntos por columna y archivar todas las de Hecho |


# Estructura de pruebas del repositorio
La organización actual de los archivos relacionados con pruebas es:
```

```

## Ventajas de la estrategia seleccionada

La estrategia de pruebas fue diseñada porque permite:

* Detección temprana: las pruebas de componentes identifican problemas sin levantar todo el sistema.

* Aislamiento: las pruebas de integración utilizan una base de datos independiente.

* Validación funcional: Playwright comprueba acciones reales del usuario.

* Reproducibilidad: Docker facilita ejecutar las pruebas en diferentes equipos.

* Automatización: GitHub Actions ejecuta las verificaciones en Pull Requests.

* Mantenibilidad: las pruebas se organizan según su responsabilidad.

* Trazabilidad: los resultados pueden asociarse a commits, Pull Requests e incidencias de Jira.

* Prevención de regresiones: las funcionalidades existentes pueden verificarse nuevamente después de introducir cambios.

El objetivo es mantener una estrategia progresiva, incorporando nuevas pruebas a medida que aumente la complejidad de Mira.

## Estructura en el repositorio
```
.
  ├── apps/
  │   ├── api/
  │   │   └── tests/
  │   │       ├── integration/   (4 pruebas)
  │   │       └── unit/          (3 pruebas)
  │   └── web/
  │       └── src/
  │           ├── layout/        (1 prueba)
  │           └── pages/         (3 pruebas)
  └── tests/
      └── e2e/                   (4 pruebas)
```
