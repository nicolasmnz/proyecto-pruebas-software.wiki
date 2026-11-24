## Objetivo y alcance

Validar las funcionalidades implementadas en `develop` con pruebas breves y reproducibles.
La entrega conserva las suites existentes; no agrega pruebas de carga ni nuevos navegadores.
La cantidad de casos es una referencia, no un criterio de calidad por sí sola.

| Nivel | Herramienta | Casos | Responsabilidad |
| --- | --- | ---: | --- |
| Calidad y build | ESLint + TypeScript | — | Lint, tipos y compilación de API y web |
| Unitarias API | Jest | 34 | Contraseñas, UUID y controladores con dependencias simuladas |
| Componentes y utilidades web | Vitest + React Testing Library | 651 | Reglas, formularios, estados, errores y navegación con API simulada |
| Integración API | Jest + Supertest + PostgreSQL | 186 | Contratos HTTP y persistencia real en PostgreSQL aislado |
| E2E | Playwright (Chromium) | 55 | 54 escenarios de usuario y una preparación de sesión |
| **Total** | | **926** | |

Cifras de la ejecución del 20-11-2026 sobre `develop` (commit `6a302cf`). La referencia
vigente es la tabla de [Pruebas del README](https://github.com/nicolasmnz/proyecto-pruebas-software#pruebas).

## Cobertura por funcionalidad

| Funcionalidad implementada | Evidencia existente |
| --- | --- |
| Login y sesión | Validación de credenciales, usuario inactivo, errores, redirecciones internas, persistencia y cierre de sesión |
| Usuarios y proyectos | CRUD de API, correos normalizados y duplicados, IDs inválidos; crear, buscar, editar, archivar y restaurar proyectos |
| Tablero Kanban | Crear, editar, mover, ordenar, asignar, archivar y restaurar; filtros, WIP orientativo y proyecto archivado de solo lectura en la interfaz |
| Épicas | CRUD, asignación y desvinculación; avance, archivo y herencia desde historias en la interfaz |
| Sprints | CRUD, validación de fechas, backlog, asignación de tareas y devolución al backlog al eliminar |
| Miembros y ruleta | Candidatos elegibles, carga ponderada, confirmación y cancelación; no asignar automáticamente al girar |
| Panel y mis tareas | Acceso por rol en la interfaz, avances, carga, vencidas, filtros y enlaces a tareas |
| Temas | Preferencias persistentes, tema del sistema, acentos, contraste y aplicación inicial |

Esta matriz describe cobertura existente; no implica que cada regla esté repetida en todos
los niveles. Las reglas detalladas se comprueban en unitarias y componentes; los contratos
y datos, en integración; E2E verifica recorridos completos representativos.

## Ejecución local y aislamiento

Requisitos: Node 24, dependencias instaladas con `npm ci`, Docker y Compose.

```bash
npm run lint
npm run typecheck
npm run test:unit
npm run build
npm run db:test:up
npm run test:integration
```

La integración usa `compose.test.yml`, una base exclusiva de pruebas que se vacía entre
casos. Ejecutarla en serie, sin compartir esa base con otra suite.

Para E2E, levantar la aplicación con el esquema y el seed original según el README antes
de `npm run test:e2e`. La sesión generada en `playwright/.auth/` no se versiona ni se envía
al contexto Docker. Los E2E aceptan `BASE_URL` (o `E2E_BASE_URL`) y `E2E_API_URL`; sin
variables usan los puertos locales (`5173` y `3000`).

## Integración continua

GitHub Actions y Jenkins ejecutan las mismas suites y no se invocan entre sí.

- **GitHub Actions** se ejecuta al abrir un PR hacia `develop` o `main` y al hacer push a esas ramas.
- **Jenkins** se ejecuta en el agente `node24-docker`, que tiene su propio motor Docker. Cada
  build crea bases PostgreSQL nuevas y usa puertos dinámicos, así que no interfiere con la
  aplicación de desarrollo ni con otros builds.

| Job de Jenkins | Qué construye | Cuándo |
| --- | --- | --- |
| `mira-ci` (multibranch) | El commit exacto de cada rama (`main`, `develop`, funcionalidades) y de cada PR, fusionado con su rama de destino | Por webhook al hacer push o abrir un PR, o en el escaneo de cada hora |
| `mira-ci-local` | El repositorio local, incluidos los cambios sin commit | Antes de abrir un PR, con `make jenkins-verify` |

```bash
bash scripts/jenkins.sh up   # Jenkins, agente y Docker dedicado
make jenkins-verify          # valida el Jenkinsfile y ejecuta mira-ci-local
```

No hace falta levantar la aplicación antes: el pipeline prepara API, web y bases, y limpia
sus recursos al terminar. Configuración, webhook y credenciales: [guía de Jenkins](Jenkins).

## Criterios de aprobación

Un build de Jenkins queda en **SUCCESS** solo si se cumplen las tres condiciones:

- lint, typecheck, build y las suites unitarias, de componentes, de integración y E2E terminan sin errores;
- los reportes JUnit y JSON se generan y no tienen fallos;
- la limpieza elimina los contenedores, volúmenes e imágenes del build.

En cualquier otro caso queda en **FAILURE**. En GitHub Actions, el criterio equivalente es
que todos los jobs terminen en verde. Un fallo reproducible de un recorrido comprometido bloquea la
aprobación.

