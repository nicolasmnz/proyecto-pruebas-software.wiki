# Ejecución

El pipeline definido en `Jenkinsfile` se ejecuta en el agente `node24-docker`, con Node.js 24 y Docker Compose. Instala las dependencias mediante `npm ci` y ejecuta las etapas de calidad, pruebas y compilación.

Se dispone de dos jobs:

- **`mira-ci`**: obtiene el código desde el repositorio configurado en Jenkins.
- **`mira-ci-local`**: valida una copia del código local, incluidos cambios sin commit. 

Requisitos del host: Docker con contenedores Linux y Docker Compose v2, Bash, OpenSSL y acceso de red a Docker Hub, npm, GitHub y al sitio de plugins de Jenkins. En Windows, ejecutar desde **WSL** con la integración de DockerDesktop habilitada. La verificación local también usa Git y Python 3.

## Generar la contraseña de administrador

En una instalación nueva, no es necesario tener una contraseña previamente. Desde la raíz del repositorio, ejecutar:

```bash
bash scripts/jenkins.sh up
# Equivalente: make jenkins-up
```

El script genera automáticamente una contraseña aleatoria si `.jenkins/secrets/admin_password` no existe o está vacío. El archivo está ignorado por Git y Docker, y su contenido no se imprime en los logs.

```bash
cat .jenkins/secrets/admin_password
```

El comando actualiza la copia local, valida el Jenkinsfile y lanza el build. **Build Now** en `mira-ci-local` reutiliza la última copia generada.

Si una etapa falla, las siguientes se omiten. Al finalizar, se publican los reportes disponibles y se eliminan los contenedores y volúmenes creados para el build.

Este procedimiento conserva una contraseña existente y crea el archivo con permisos restringidos.

La primera construcción descarga Jenkins, plugins y Chromium, por lo que puede tardar varios minutos. Una vez iniciado, abrir <http://localhost:8080> e ingresar con:

- **Usuario:** `admin`
- **Contraseña:** consultar localmente el archivo generado:

```bash
cat .jenkins/secrets/admin_password
```

>**Si Jenkins ya estaba configurado y se perdió el archivo local**, generar otro archivo no cambia la contraseña del usuario existente. Es necesario recuperar la contraseña vigente o restablecerla en Jenkins y actualizar `.jenkins/secrets/admin_password` con ese mismo valor para que funcione la verificación local

# Pruebas incluidas en Jenkins

| Etapa | Alcance | Comando principal |
|---|---|---|
| Calidad | Análisis estático con ESLint y comprobación de tipos TypeScript. | `npm run lint` y `npm run typecheck` |
| Unitarias API | Contraseñas, UUID y controladores de autenticación, épicas y sprints mediante Jest. | `npm run test:unit -w apps/api` |
| Componentes y utilidades web | Páginas, componentes, autenticación y utilidades mediante Vitest y Testing Library. | `npm run test -w apps/web` |
| Build | Compilación de la API y del frontend. | `npm run build` |
| Integración API | Endpoints de salud, autenticación, usuarios, proyectos, miembros, tablero, tareas asignadas, épicas y sprints, con Supertest y PostgreSQL real. | `npm run test:integration -w apps/api` |
| E2E Chromium | Flujos de usuario en navegador: inicio de sesión, proyectos, tablero Kanban, dashboard, tareas, épicas, sprints, temas y ruleta. | `npm run test:e2e -- --reporter=list,html,junit` |

Las pruebas de integración y E2E utilizan bases de datos separadas. Cada build dispone de recursos Docker propios para evitar interferencias entre ejecuciones.

# Evidencia

| Indicador | Resultado |
|---|---|
| Estado final | **SUCCESS** |
| Pruebas aprobadas | **280** |
| Código utilizado | Copia local con cambios sin commit |
| Limpieza de recursos Docker | Verificada |

La evidencia se conserva en:

- `reports/jenkins-validation.json`: resultado, enlace al build, total de pruebas y verificación de limpieza.
- `reports/jenkins-console.log`: salida de la ejecución.
- **Artifacts** del build: resultados JSON de la API, reportes JUnit de web y E2E, informe HTML de Playwright y logs de contenedores.

El total de 280 pruebas corresponde a esa ejecución, registrada como evidencia de la Entrega 2. Desde entonces se agregaron pruebas, así que no es el total actual: el total vigente, con la fecha y el commit de la ejecución de la que sale, está en la [tabla de pruebas del README](https://github.com/nicolasmnz/proyecto-pruebas-software#pruebas).

# Observación: GitHub Actions

GitHub Actions mantiene su pipeline independiente en `.github/workflows/ci.yml`, ejecutado ante **push** y **pull requests** hacia `develop` y `main`.

El workflow incluye tres jobs:

1. **Quality checks**: lint, tipos, pruebas unitarias y de componentes, y compilación.
2. **Integration tests**: pruebas de API con PostgreSQL, después de calidad.
3. **E2E tests**: pruebas con Chromium, después de calidad e integración.

Jenkins y GitHub Actions no se invocan entre sí ni comparten bases de datos. Si ambos reciben el mismo código, ambos ejecutan sus pruebas. El resultado de `mira-ci-local` valida la copia local utilizada y no acredita por sí solo una ejecución satisfactoria en GitHub Actions.
