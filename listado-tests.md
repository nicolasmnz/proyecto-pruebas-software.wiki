Estos son los archivos `.test.tsx` del repo, 6 en total, todos en `apps/web/src/`. Las llamadas `test/it` son las que ve un `grep`; los tests reales son algo más, porque las pruebas con `test.each` se ejecutan una vez por caso. Pero esas llamadas son las que cuenta el script de abajo, así que sirven para listarlos.

| Archivo | Qué prueba |
| --- | --- |
| `apps/web/src/components/BoardProgress.test.tsx` | Barra de progreso del tablero: tareas, puntos y porcentaje |
| `apps/web/src/layout/Layout.test.tsx` | Layout general y barra lateral |
| `apps/web/src/pages/BoardPage.test.tsx` | Tablero Kanban: columnas, crear, mover, reordenar, archivar, filtros, límites y ficha de la tarea |
| `apps/web/src/pages/CreateProjectPage.test.tsx` | Página de crear proyecto |
| `apps/web/src/pages/ProjectDetailPage.test.tsx` | Detalle del proyecto: editar, archivar y restaurar |
| `apps/web/src/pages/ProjectsPage.test.tsx` | Listado y búsqueda de proyectos |

Tu compañero pidió solo los `.test.tsx`, pero la wiki probablemente también quiera los demás archivos de prueba. Los dejo aquí por si acaso.

**Otros tests de la web (`.test.ts`, sin JSX):**
- `apps/web/src/utils/boardFilters.test.ts`
- `apps/web/src/utils/format.test.ts`

**API, unitarias (Jest):**
- `apps/api/tests/unit/auth.controller.test.ts`
- `apps/api/tests/unit/password.test.ts`
- `apps/api/tests/unit/uuid.test.ts`

**API, integración (Jest + Supertest):**
- `apps/api/tests/integration/auth.test.ts`
- `apps/api/tests/integration/board.test.ts`
- `apps/api/tests/integration/health.test.ts`
- `apps/api/tests/integration/project.test.ts`
- `apps/api/tests/integration/user.test.ts`

**E2E (Playwright, `.spec.ts`):**
- `tests/e2e/create-project.spec.ts`
- `tests/e2e/edit-archive-project.spec.ts`
- `tests/e2e/smoke.spec.ts`
- `tests/e2e/view-kanban-board.spec.ts`
- `tests/e2e/view-projects.spec.ts`

Si te piden el listado con los nombres de cada prueba, para pegarlo en la wiki, esto lo imprime con el formato del repo:

```bash
git ls-files | grep -E "\.test\.tsx$" | sort
npx vitest list apps/web      # lista los nombres de los tests de la web
```

Los parches anteriores agregan `BoardProgress.test.tsx` y `BoardPage.test.tsx` (este último ya existía y creció). Si tu compañero revisa la rama antes de aplicarlos, no los verá.

Sí, aquí van las tablas por tipo de prueba, con el mismo formato. Lo que cada una prueba lo saqué leyendo los nombres reales de los tests.

## Unitarias de la API (Jest) — `npm run test:unit`

| Archivo | Qué prueba |
| --- | --- |
| `apps/api/tests/unit/auth.controller.test.ts` | Controlador de login: 400 sin credenciales, 401 si el usuario no existe o la contraseña es incorrecta, 403 si está desactivado y 200 sin exponer el hash |
| `apps/api/tests/unit/password.test.ts` | Utilidad de contraseñas: el hash no guarda texto plano, usa sal distinta en cada llamada y `verifyPassword` acepta o rechaza según corresponda |
| `apps/api/tests/unit/uuid.test.ts` | `isUuid`: acepta UUID válidos (incluidas mayúsculas) y rechaza formatos incorrectos, vacíos o demasiado largos |

## Integración de la API (Jest + Supertest + PostgreSQL) — `npm run test:integration`

| Archivo | Qué prueba |
| --- | --- |
| `apps/api/tests/integration/health.test.ts` | `GET /api/health` responde 200 |
| `apps/api/tests/integration/auth.test.ts` | Alta de usuario con contraseña hasheada y login: 200 con credenciales válidas y 401 con contraseña incorrecta |
| `apps/api/tests/integration/user.test.ts` | CRUD de usuarios: listar, obtener (200/404), crear y rechazar correo duplicado |
| `apps/api/tests/integration/project.test.ts` | Proyectos: listar, obtener (200/404, id que no es UUID), crear, editar, validar nombre (máx. 150), archivar y restaurar |
| `apps/api/tests/integration/board.test.ts` | Tablero Kanban: columnas y orden, numeración `#N` (incluye altas simultáneas), crear, mover, reordenar, archivar y restaurar (una y todas las de Hecho), ficha, edición con responsable, eliminar y límites de trabajo. Cubre validaciones, 404 y 409 en proyectos archivados |

## Componentes y páginas de la web (Vitest + React Testing Library, `*.test.tsx`)

| Archivo | Qué prueba |
| --- | --- |
| `apps/web/src/components/BoardProgress.test.tsx` | Barra de progreso del tablero: tareas, puntos y porcentaje, con respaldo por tareas si nadie estimó |
| `apps/web/src/layout/Layout.test.tsx` | Barra lateral: proyectos recientes, botón Nuevo proyecto, menú móvil, carpeta Archivados y enlaces activos |
| `apps/web/src/pages/CreateProjectPage.test.tsx` | Crear proyecto: formulario, envío y redirección, cancelar, error de la API y nombre solo con espacios |
| `apps/web/src/pages/ProjectsPage.test.tsx` | Listado: carga, vacío, error con reintento, búsqueda sin tildes ni mayúsculas, búsqueda desde la URL y pestañas de activos y archivados |
| `apps/web/src/pages/ProjectDetailPage.test.tsx` | Detalle del proyecto: carga, 404, error, edición, archivado con diálogo accesible (Escape y foco) y restauración |
| `apps/web/src/pages/BoardPage.test.tsx` | Tablero Kanban: columnas e identificadores, crear, mover (arrastre y selector), reordenar, archivar, ficha de tarea (ver, editar, eliminar), filtros, límites, puntos por columna y progreso. Cubre errores de la API y proyectos archivados de solo lectura |

## Utilidades de la web (Vitest, `*.test.ts`)

| Archivo | Qué prueba |
| --- | --- |
| `apps/web/src/utils/boardFilters.test.ts` | Filtrado del tablero: búsqueda por título o `#número`, filtros de tipo, prioridad y responsable, y combinación de criterios |
| `apps/web/src/utils/format.test.ts` | `formatDueDate`: la fecha límite no se corre de día por la zona horaria |

## E2E (Playwright) — `npm run test:e2e`

| Archivo | Qué prueba |
| --- | --- |
| `tests/e2e/smoke.spec.ts` | La web y la API están disponibles |
| `tests/e2e/create-project.spec.ts` | El usuario crea un proyecto |
| `tests/e2e/view-projects.spec.ts` | La portada redirige al listado, búsqueda y detalle de un proyecto, y mensaje de proyecto inexistente |
| `tests/e2e/edit-archive-project.spec.ts` | Editar nombre y descripción, y archivar un proyecto, encontrarlo en Archivados y restaurarlo |
| `tests/e2e/view-kanban-board.spec.ts` | Tablero Kanban de extremo a extremo: abrirlo desde el detalle, crear, mover, archivar y restaurar, ficha (editar, asignar y eliminar), buscar, reordenar, definir un límite, puntos por columna y archivar todas las de Hecho |

Los totales por tipo, según el README, son: **20** unitarias de API, **109** de integración, **133** de web (componentes y utilidades) y **18** E2E. No puse conteos por archivo porque las pruebas con `test.each` cuentan más de una vez y no quería dar cifras inexactas.