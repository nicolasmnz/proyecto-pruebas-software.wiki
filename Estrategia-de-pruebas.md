# Estrategia de pruebas de la entrega — PPDS-10

## Objetivo y alcance

Validar las funcionalidades implementadas en develop con pruebas breves y reproducibles.
La entrega conserva las suites existentes; no agrega pruebas de carga ni nuevos navegadores.
La cantidad de casos es una referencia, no un criterio de calidad por sí sola.

| Nivel | Casos actuales | Responsabilidad |
| --- | ---: | --- |
| Calidad y build | — | ESLint, TypeScript y compilación de API y web |
| Unitarias API | 34 | Contraseñas, UUID y controladores con dependencias simuladas |
| Componentes y utilidades web | 650 | Reglas, formularios, estados, errores y navegación con API simulada |
| Integración API | 186 | Contratos HTTP y persistencia real en PostgreSQL aislado |
| Playwright Chromium | 38 | 37 escenarios de usuario y una preparación de sesión |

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
los niveles. Las reglas detalladas se comprueban en unitarias/componentes y los contratos
y datos en integración; E2E verifica recorridos completos representativos.

El CRUD por ID de épicas y sprints ya tiene pruebas. La nota de mejoras futuras de la wiki
de Entrega 2 que lo declara pendiente debe considerarse histórica. Este documento y el
README reflejan el estado actual; no se modifica la wiki remota desde esta rama.

## Ejecución y aislamiento

Requisitos: Node 24, dependencias instaladas con `npm ci`, Docker y Compose.

```bash
npm run lint
npm run typecheck
npm run test:unit
npm run build
npm run db:test:up
npm run test:integration
```

La integración local usa `compose.test.yml`, una base exclusiva de pruebas que se vacía
entre casos. Ejecutarla en serie, sin compartir esa base con otra suite. Para E2E local,
levantar una instancia con esquema y seed según el README antes de `npm run test:e2e`.
La sesión generada en `playwright/.auth/` no se versiona ni se envía al contexto Docker.

Para validar todo con bases nuevas y puertos aislados:

```bash
make jenkins-verify
```

Requiere Jenkins y su agente iniciados con `bash scripts/jenkins.sh up`. No necesita
levantar previamente la aplicación: el pipeline prepara API, web y bases y limpia sus
recursos al terminar. Ver [guía Jenkins](https://github.com/nicolasmnz/proyecto-pruebas-software/wiki/Jenkins).

GitHub Actions ejecuta calidad, unitarias/componentes, build, integración y E2E al abrir
un PR hacia develop/main o al hacer push a esas ramas. Jenkins ejecuta las mismas suites
en su agente. No se invocan entre sí. Los E2E respetan `E2E_API_URL` y `E2E_BASE_URL`;
sin variables conservan los puertos locales usados por Actions.

## Mantener pruebas ligeras y precisas

- Un solo navegador: Chromium. En CI, un worker E2E y PostgreSQL de integración en serie.
- Reutilizar una sesión inicial; crear datos propios para escenarios que modifican estado.
- Esperar condiciones observables, sin pausas fijas para estabilizar pruebas.
- Ruleta con aleatoriedad controlada y movimiento reducido en E2E; temporizadores simulados en componentes.
- Mantener pruebas de contraste parametrizadas: son cálculos baratos, no recorridos de navegador.
- Agregar casos solo ante una regla implementada sin cobertura o una regresión concreta.
- Investigar reintentos: un caso que pasa solo al reintentarse debe registrarse como inestable.


## Límites y mejoras posteriores

Fuera del alcance implementado: tokens y permisos de API, comentarios, actividad y
administración de miembros. Los permisos de navegación y de solo lectura descritos son
de interfaz; estas pruebas no certifican seguridad de la API.

Para una iteración posterior: contratos aislados de clientes HTTP, concurrencia de correos
y movimientos, rollback y casos límite adicionales de usuarios y asociaciones entre
proyectos. No son ampliaciones necesarias para corregir la compatibilidad de CI de esta
entrega. Un fallo reproducible de un recorrido comprometido sí bloquea su aprobación.


