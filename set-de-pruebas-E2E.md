# Set de pruebas E2E

Las pruebas E2E se escriben con **Playwright** y se ejecutan en **Chromium** sin navegador visible. Están en `tests/e2e/` y recorren la aplicación como lo haría un usuario: inician sesión, navegan, completan formularios y comprueban lo que se ve en pantalla y lo que queda guardado.

| Indicador | Valor |
|---|---|
| Casos | **55** (54 escenarios de usuario + la preparación de sesión) |
| Archivos | 17 specs |
| Origen de la cifra | `npx playwright test --list` sobre `develop` (`37f5ddb`) |
| Última ejecución | 20-11-2026, local, 55 de 55 en verde y sin reintentos |

El total vigente de todas las suites está en la [tabla de pruebas del README](https://github.com/nicolasmnz/proyecto-pruebas-software#pruebas). Al agregar o quitar un caso hay que actualizar esta página y esa tabla.

---

# Escenarios críticos

Cobertura de los escenarios que sugiere el enunciado de la Entrega 3:

| Escenario del enunciado | Cómo se cubre | Specs |
|---|---|---|
| **CRUD Happy Path** | Un flujo completo de proyecto (crear → listar → ver detalle → editar → archivar) y el CRUD de tareas en el tablero (crear, editar, asignar, mover y eliminar) | `project-lifecycle`, `create-project`, `edit-archive-project`, `view-kanban-board` |
| **Validaciones / errores** | Campos obligatorios y límites de largo en proyectos y tareas, fechas inválidas en sprints, credenciales incorrectas y recursos inexistentes | `create-project-validation`, `create-task-validation`, `sprints`, `login`, `view-projects`, `view-kanban-board` |
| **Búsqueda / filtro** | Búsqueda de proyectos con y sin coincidencias; búsqueda de tareas por título y número; filtro del tablero por épica | `view-projects`, `view-kanban-board`, `epics` |
| **Login / permisos** | Redirección sin sesión, cuenta desactivada, contraseña incorrecta, cierre de sesión y panel solo para dueños y jefes de proyecto | `login`, `dashboard` |
| **Navegación clave** | Cada vista principal carga sin errores de JavaScript ni respuestas 5xx; la aplicación y la API responden | `navigation`, `smoke`, `view-projects` |

Además se cubren las funcionalidades propias de la aplicación: épicas, sprints, panel del proyecto, Mis tareas, ruleta de asignación y temas.

## Flujos reemplazados por un equivalente

- **Eliminar un proyecto → archivarlo.** La interfaz no elimina proyectos: los archiva. El proyecto sale del listado de activos, queda en *Archivados* como solo lectura y se puede restaurar. `project-lifecycle.spec.ts` usa ese paso como el "eliminar" del CRUD. Las tareas sí se eliminan desde su ficha (`view-kanban-board.spec.ts`).
- **Limpieza de datos.** Los proyectos que crea cada prueba se eliminan por la API al terminar, aunque la prueba falle, para no afectar a las demás. La estrategia completa está en [[estrategia de datos de las pruebas E2E]].

---

# Listado de casos

## Preparación

| Caso | Qué valida |
|---|---|
| `auth.setup.ts` › iniciar sesión | Inicia sesión con `ana@pruebas.cl` y guarda la sesión que reutilizan los demás specs |

## Proyectos

| Caso | Qué valida |
|---|---|
| `project-lifecycle` › usuario crea, lista, abre, edita y archiva un proyecto | El CRUD completo en un solo flujo: lo crea desde la interfaz, lo encuentra en el listado, abre su detalle, edita nombre y descripción (persisten al recargar) y lo archiva; queda de solo lectura, sale de los activos y aparece en *Archivados* |
| `create-project` › usuario puede crear un proyecto | El formulario crea el proyecto (la API responde 201), lleva a su detalle y el proyecto queda guardado |
| `edit-archive-project` › usuario edita el nombre y la descripción | Los cambios se ven en el detalle y quedan guardados en la API |
| `edit-archive-project` › usuario archiva un proyecto, lo encuentra en Archivados y lo restaura | Tras confirmar, el proyecto sale de los activos, aparece en *Archivados* y vuelve a ser editable al restaurarlo |
| `view-projects` › la portada redirige al listado de proyectos | `/` lleva a `/projects` |
| `view-projects` › usuario busca un proyecto y abre su detalle | La búsqueda deja un solo resultado, se guarda en la URL (`?q=`) y el enlace abre el detalle con su descripción |
| `view-projects` › una búsqueda sin coincidencias muestra el estado vacío y se puede limpiar | Muestra «No hay proyectos que coincidan con…», lo conserva al recargar y «Limpiar búsqueda» vuelve a mostrar todos |
| `view-projects` › un proyecto inexistente muestra un mensaje | Un id que no existe muestra «Proyecto no encontrado» |

## Validaciones de formularios

| Caso | Qué valida |
|---|---|
| `create-project-validation` › con el nombre vacío el navegador no envía el formulario | El `required` del navegador bloquea el envío y no sale ninguna petición a la API |
| `create-project-validation` › un nombre con solo espacios muestra el error y, al corregirlo, se crea | El formulario muestra «El nombre del proyecto es obligatorio.» sin enviar nada; con un nombre válido se crea |
| `create-project-validation` › el campo nombre no admite más de 150 caracteres | El campo se queda en 150 caracteres aunque se escriban más |
| `create-project-validation` › si se salta el límite del navegador, la API rechaza el nombre y el formulario muestra el error | Sin el límite del campo, la API responde 400, el formulario muestra el error y no se crea nada |
| `create-task-validation` › con el título vacío el navegador no envía la tarea | El `required` bloquea el envío: el formulario sigue abierto, la columna no cambia y no hay petición |
| `create-task-validation` › un título con solo espacios muestra el error y, al corregirlo, se crea | Muestra «El título es obligatorio.» y devuelve el foco al título; con un título válido la tarea aparece en la columna |

## Tablero Kanban

| Caso | Qué valida |
|---|---|
| `view-kanban-board` › usuario abre el tablero desde el detalle del proyecto | El enlace abre el tablero con sus tres columnas y las tarjetas del seed |
| `view-kanban-board` › un proyecto inexistente muestra un mensaje | El tablero de un proyecto que no existe muestra «Proyecto no encontrado» |
| `view-kanban-board` › usuario crea una tarea en la columna En progreso | El formulario de la columna crea la tarea, que aparece en esa columna y persiste al recargar |
| `view-kanban-board` › usuario mueve una tarea a Hecho y el cambio persiste | Mover cambia la columna de la tarea y se mantiene al recargar |
| `view-kanban-board` › usuario archiva y restaura una tarea de Hecho | Archivar la saca de la columna sin cambiar el progreso, persiste al recargar y al restaurarla vuelve a *Hecho* |
| `view-kanban-board` › usuario edita la tarea, la asigna y luego la elimina | La ficha permite editar título y responsable (persisten al recargar) y eliminar la tarea tras confirmar |
| `view-kanban-board` › usuario busca una tarea por título y por número | La búsqueda filtra por texto y por `#número`, muestra «Mostrando 1 de 3 tareas» y «Limpiar filtros» restaura todo |
| `view-kanban-board` › usuario reordena una tarea dentro de la columna y el orden persiste | «Bajar» cambia el orden de la columna y se mantiene al recargar |
| `view-kanban-board` › usuario define un límite y la columna se marca al superarlo | El límite de trabajo en curso se guarda, la columna indica que lo supera y persiste al recargar |
| `view-kanban-board` › usuario ve los puntos de la columna y archiva todas las de Hecho | La columna suma los puntos, «Archivar todas» la vacía y el progreso las sigue contando como hechas |
| `roulette` › usuario gira la ruleta en una tarea sin responsable y se la asigna al elegido | Solo participan quienes pueden recibir tareas (no el integrante de solo lectura), cancelar no asigna y la asignación queda guardada |

## Épicas y sprints

| Caso | Qué valida |
|---|---|
| `epics` › usuario crea una épica, le asigna una tarea y filtra el tablero por ella | La épica se crea y persiste, se asigna desde la ficha de la tarea, su avance cuenta la tarea y «Ver en el tablero» filtra por ella |
| `epics` › usuario edita el estado de una épica y la archiva | El estado cambia y persiste; al archivarla sale del listado pero sus tareas siguen en el tablero |
| `epics` › el detalle del proyecto resume las épicas y permite crear una | El detalle muestra el resumen con su avance y un acceso para crear una épica |
| `sprints` › usuario crea un sprint, le asigna una tarea del backlog y lo elimina | La tarea pasa del backlog al sprint (persiste al recargar) y vuelve al backlog al eliminar el sprint |
| `sprints` › usuario valida las fechas, activa sprints y ve el aviso de varios activos | Una fecha de término anterior a la de inicio no se guarda; un segundo sprint activo se permite, pero se avisa |

## Panel del proyecto y Mis tareas

| Caso | Qué valida |
|---|---|
| `dashboard` › la dueña ve el avance, el sprint, las épicas, la carga y las vencidas | El panel muestra el avance, el sprint activo con sus días restantes, las épicas, la carga por integrante y las tareas vencidas, que abren su ficha |
| `dashboard` › sin sprint activo el panel lo indica | La tarjeta del sprint informa que no hay uno activo |
| `dashboard` › quien no es dueño ni jefe de proyecto no ve el panel | Un usuario sin ese rol no ve el enlace al panel y, si abre su URL, ve «Panel solo para la jefatura del proyecto» |
| `my-tasks` › usuario ve sus tareas por fecha, con las vencidas marcadas, y abre una en el tablero | Las tareas se ordenan por fecha límite, las vencidas se marcan, las terminadas se muestran a pedido (`?done=1`) y cada una abre su ficha |
| `my-tasks` › un usuario sin tareas ve el estado vacío | Muestra que no tiene tareas asignadas y «0 tareas pendientes» |

## Sesión y permisos

| Caso | Qué valida |
|---|---|
| `login` › usuario sin sesión es llevado al login y vuelve a la página que pidió | Una página interna sin sesión lleva a `/login` y, al entrar, vuelve a la página pedida |
| `login` › una cuenta desactivada no puede entrar | La cuenta desactivada del seed (`sofia@pruebas.cl`) recibe «Usuario desactivado» y sigue en `/login` |
| `login` › al cerrar sesión no se puede volver a las páginas internas | Tras cerrar sesión, las páginas internas vuelven a pedir login |
| `login` › lo que se crea queda a nombre del usuario conectado | Lo creado desde la interfaz queda registrado con el usuario de la sesión |
| `login` › contraseña incorrecta muestra error genérico y no crea sesión | Muestra «Correo o contraseña incorrectos», sigue en `/login` y no guarda cookies ni datos de sesión |

## Navegación y disponibilidad

| Caso | Qué valida |
|---|---|
| `navigation` › carga la vista de Proyectos sin errores | La vista carga su encabezado sin errores de JavaScript ni respuestas 5xx |
| `navigation` › carga el detalle de un proyecto sin errores | Ídem para el detalle de un proyecto |
| `navigation` › carga el Tablero sin errores | Ídem para el tablero |
| `navigation` › carga la vista de Épicas sin errores | Ídem para épicas |
| `navigation` › carga la vista de Sprints sin errores | Ídem para sprints |
| `navigation` › carga el Panel del proyecto sin errores | Ídem para el panel del proyecto |
| `navigation` › carga Mis tareas sin errores | Ídem para Mis tareas |
| `navigation` › carga Configuración sin errores | Ídem para Configuración |
| `smoke` › frontend está disponible | La aplicación web responde y carga |
| `smoke` › API está disponible | `/api/health` responde |

## Temas

| Caso | Qué valida |
|---|---|
| `themes` › usuario elige el tema oscuro, se aplica en toda la app y se mantiene al recargar | El tema oscuro se aplica en todas las páginas, incluido el login, y se conserva al recargar |
| `themes` › «Según el sistema» cambia junto con el sistema operativo | El tema sigue al modo claro u oscuro del sistema |
| `themes` › el acento cambia los botones principales y alto contraste usa el suyo | El color de acento cambia los botones principales; el alto contraste usa su propio acento |
| `themes` › el alto contraste pasa a blanco sobre negro cuando el sistema está en modo oscuro | Con «Según el sistema», el alto contraste pasa a su versión oscura |

---

# Selectores

Los specs localizan los elementos por rol y etiqueta (`getByRole`, `getByLabel`). Para textos generados o repetidos y para valores sin rol propio usan `data-testid` (`getByTestId`). No usan posiciones, clases CSS ni recorridos del DOM. La convención y la lista de identificadores están en la sección [Selectores estables del README](https://github.com/nicolasmnz/proyecto-pruebas-software#selectores-estables-data-testid).
