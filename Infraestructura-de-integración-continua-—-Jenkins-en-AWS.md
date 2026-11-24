## 1. Objetivo

Se implementó una infraestructura de integración continua para Mira mediante Jenkins, con el objetivo de automatizar la validación de cambios, ejecutar pruebas sobre Pull Requests, publicar resultados en GitHub y notificar al equipo mediante Slack.

Esta implementación aborda las limitaciones de la entrega anterior, en la cual Jenkins se ejecutaba localmente, dependía de ejecuciones manuales y no comunicaba sus resultados directamente a GitHub.

## 2. Arquitectura de la solución

## 2. Arquitectura de la solución

La infraestructura se distribuye entre dos instancias AWS EC2 independientes:

- **Instancia de producción:** aloja la aplicación Mira y recibe los despliegues realizados mediante GitHub Actions.
- **Instancia de integración continua:** aloja Jenkins y los componentes necesarios para ejecutar las pruebas automatizadas.

```mermaid
flowchart TD
    GH[Repositorio GitHub]

    subgraph USERS[Usuarios autorizados]
        ADMIN[Administrador]
        PROF[Profesor]
        AYUD[Ayudante]
    end

    GH --> GA[GitHub Actions]

    subgraph PROD[EC2 - Producción]
        MIRA[Aplicación Mira]
    end

    GA -->|Despliegue| MIRA

    subgraph AWS[EC2 - Integración continua]
        CADDY[Caddy - Proxy inverso HTTPS]
        AUTH[Autenticación y matriz de permisos]
        JC[Jenkins Controller]
        PRIVATE[Proxy privado]

        CADDY --> AUTH
        AUTH --> JC
        CADDY -->|Webhook| JC

        subgraph DOCKER[Entorno Docker]
            JA[Jenkins Agent]
            DIND[Docker-in-Docker]

            JA <-->|Docker API| DIND

            subgraph TEST[Entorno temporal de pruebas]
                DB[PostgreSQL]
                API[API]
                WEB[Frontend]
            end

            DIND --> DB
            DIND --> API
            DIND --> WEB
        end

        JA <-->|WebSocket| PRIVATE
        PRIVATE <--> JC
    end

    GH -->|Webhook HTTPS| CADDY
    JC -->|GitHub Checks| GH
    JC -->|Notificaciones| SLACK[Slack - Canal Jenkins]

    ADMIN -->|HTTPS - Administración| CADDY
    PROF -->|HTTPS - Solo lectura| CADDY
    AYUD -->|HTTPS - Solo lectura| CADDY

    EB[EventBridge Scheduler] -->|Start / Stop| AWS
```

La separación de ambientes permite que las pruebas automatizadas no interfieran con la disponibilidad ni con los datos de producción.

El acceso a Jenkins se realiza mediante cuentas individuales, diferenciando los permisos administrativos de los permisos de revisión académica asignados al profesor y al ayudante.

> Las credenciales de acceso fueron proporcionadas de forma individual y confidencial a cada integrante

## 3. Implementación de Jenkins en AWS

### 3.1. Infraestructura del servidor

Se configuró una instancia EC2 con las siguientes características:

| Característica | Configuración |
|---|---|
| Proveedor | Amazon Web Services |
| Región | US East — Ohio (`us-east-2`) |
| Instancia | `m7i-flex.large` |
| Procesadores | 2 vCPU |
| Memoria RAM | 8 GB |
| Sistema operativo | Ubuntu Server 24.04 LTS |
| Controlador Jenkins | Instalación nativa |
| Entorno de ejecución | Docker |

La instancia fue seleccionada considerando los recursos necesarios para ejecutar simultáneamente los servicios de prueba, PostgreSQL, Node.js y Chromium, manteniendo un consumo de créditos controlado.

### 3.2. Exposición del servidor

Para permitir la comunicación con GitHub y el acceso remoto, se configuraron los siguientes componentes:

| Componente | Función |
|---|---|
| Elastic IP | Mantener una dirección IP pública persistente. |
| DuckDNS | Proporcionar un dominio asociado a la instancia. |
| Caddy | Gestionar HTTPS y actuar como proxy inverso. |
| Security Group | Restringir los puertos accesibles desde Internet. |

El controlador Jenkins escucha exclusivamente en la interfaz local del servidor. Caddy recibe las solicitudes HTTPS y las redirige internamente hacia Jenkins.

Se optó por AWS en lugar de mantener un servidor local expuesto mediante Ngrok para reducir la dependencia de los equipos personales y proporcionar un entorno dedicado de integración continua.

**URL de Jenkins:** https://mira-jenkins.duckdns.org/

## 4. Controlador y agente de ejecución

Se conservó la separación entre el controlador Jenkins y el agente Docker desarrollada en la entrega anterior, adaptándola al entorno de AWS.

El controlador es responsable de administrar los pipelines, credenciales, configuraciones y resultados. El agente ejecuta las tareas definidas en el Jenkinsfile.

| Componente | Configuración |
|---|---|
| Controlador Jenkins | 0 ejecutores |
| Agente | `mira-agent-01` |
| Etiqueta | `node24-docker` |
| Ejecutores del agente | 1 |
| Comunicación | WebSocket |
| Java | 21 |
| Node.js | 24 |
| Navegador de pruebas | Chromium |
| Motor de contenedores | Docker-in-Docker |

Se mantuvo un único ejecutor para evitar la saturación de CPU y memoria durante la ejecución simultánea de pipelines.

### 4.1. Docker-in-Docker

El agente utiliza un daemon Docker dedicado para levantar los servicios necesarios durante las pruebas de integración y E2E.

Esta configuración permite:

- Crear entornos independientes para cada build.
- Utilizar bases de datos temporales.
- Asignar puertos dinámicamente.
- Evitar conflictos entre ejecuciones.
- Eliminar contenedores, redes y volúmenes al finalizar las pruebas.

El agente no utiliza directamente el socket Docker del servidor anfitrión. No obstante, Docker-in-Docker requiere un contenedor privilegiado, por lo que la ejecución se restringe a código proveniente de colaboradores de confianza.

## 5. Integración con GitHub

### 5.1. Autenticación y webhooks

Se creó una GitHub App dedicada a Jenkins, evitando utilizar credenciales personales para acceder al repositorio.

La aplicación cuenta con permisos específicos para:

- Leer el contenido del repositorio.
- Consultar Pull Requests.
- Publicar estados de commits.
- Publicar GitHub Checks.

El webhook utiliza HTTPS y un secreto compartido, permitiendo procesar eventos `push` y `pull_request`.

### 5.2. Multibranch Pipeline

Se reemplazó el pipeline asociado a una rama fija por un Multibranch Pipeline denominado `Mira-CI`.

Durante la primera ejecución se detectó que Jenkins descubría ramas que no requerían validación, generando una cola innecesaria de trabajos.

Para resolverlo, se restringió el descubrimiento mediante la expresión regular:

```regex
^(main|develop|PR-[0-9]+)$
```

La política de ejecución quedó definida de la siguiente manera:

| Evento | Ejecución de Jenkins |
|---|---|
| Push a `main` | Sí |
| Push a `develop` | Sí |
| Push a feature sin PR | No |
| Apertura de PR interno | Sí |
| Actualización de PR interno | Sí |
| PR desde un fork externo | No |

Los Pull Requests se validan considerando su integración con la rama de destino, permitiendo detectar incompatibilidades antes de realizar el merge.

## 6. Pipeline de integración continua

El Jenkinsfile permanece versionado en el repositorio y constituye la fuente de verdad para la ejecución de las pruebas.

Jenkins obtiene automáticamente el archivo correspondiente a la revisión evaluada, sin necesidad de mantener una copia manual en EC2.

El pipeline contempla las siguientes etapas:

| Etapa | Responsabilidad |
|---|---|
| Preparar | Checkout, trazabilidad e instalación de dependencias. |
| Calidad | Análisis estático mediante ESLint y TypeScript. |
| Unitarias API | Ejecución de pruebas Jest. |
| Componentes y utilidades web | Ejecución de pruebas Vitest. |
| Build | Compilación del backend y frontend. |
| Integración API | Validación de la API con PostgreSQL y Supertest. |
| E2E Chromium | Validación de flujos completos mediante Playwright. |
| Post Actions | Publicación de resultados, notificaciones y limpieza. |

Cada ejecución utiliza un identificador independiente para sus recursos Docker. Al finalizar, los reportes se archivan y se eliminan los recursos temporales y el workspace.

### 6.1. Validación de funcionamiento

La primera ejecución exitosa sobre `develop` obtuvo los siguientes resultados:

| Tipo de prueba | Aprobadas | Fallidas |
|---|---:|---:|
| Unitarias API | 34 | 0 |
| Componentes y utilidades web | 651 | 0 |
| Integración API | 186 | 0 |
| E2E, incluyendo setup | 55 | 0 |
| **Total** | **926** | **0** |

Posteriormente, se comprobó la ejecución automática del Pull Request #44.

Estas ejecuciones permitieron verificar el funcionamiento del agente, Docker-in-Docker, los webhooks y la publicación de resultados en GitHub.

## 7. Integración con Slack — PPDS-45

Se incorporó Slack como mecanismo de comunicación de los resultados de integración continua.

Para ello, se configuró una aplicación personalizada, el plugin Slack Notification y un canal dedicado denominado `#jenkins`.

El token de autenticación se almacena mediante Jenkins Credentials y no forma parte del código fuente.

Las notificaciones se generan desde el bloque `post` del Jenkinsfile e incluyen:

- Resultado de la ejecución.
- Nombre del trabajo y número de build.
- Rama y Pull Request asociado.
- Identificador del commit.
- Duración de la ejecución.
- Enlace al resultado en Jenkins.

Una falla en la comunicación con Slack no debe modificar innecesariamente el resultado de las pruebas.

## 8. Seguridad y acceso

Se implementaron medidas de seguridad orientadas a proteger el servidor, las credenciales y los recursos de ejecución.

| Medida | Propósito |
|---|---|
| HTTPS | Cifrar las comunicaciones externas. |
| Matrix Authorization Strategy | Administrar permisos por usuario. |
| Cuentas individuales | Diferenciar los accesos administrativos y académicos. |
| Acceso anónimo deshabilitado | Restringir el acceso a usuarios autorizados. |
| Content Security Policy | Reducir riesgos asociados a contenido web malicioso. |
| Jenkins Credentials | Proteger tokens y claves de autenticación. |
| Controlador sin ejecutores | Evitar ejecutar pruebas directamente sobre Jenkins. |
| Security Group | Limitar la exposición de servicios. |

### 8.1. Perfiles de acceso

Se configuraron cuentas independientes mediante Matrix Authorization Strategy, aplicando el principio de mínimo privilegio.

| Permiso | Administrador | Profesor | Ayudante |
|---|:---:|:---:|:---:|
| Acceder a Jenkins | Sí | Sí | Sí |
| Consultar pipelines | Sí | Sí | Sí |
| Consultar resultados de pruebas | Sí | Sí | Sí |
| Consultar registros y artefactos | Sí | Sí | Sí |
| Iniciar o cancelar builds | Sí | No | No |
| Modificar pipelines | Sí | No | No |
| Administrar credenciales | Sí | No | No |
| Configurar Jenkins | Sí | No | No |

Las cuentas del profesor y del ayudante poseen permisos de solo lectura, permitiendo realizar la revisión académica sin modificar el estado ni la configuración de la infraestructura.

El uso de cuentas independientes permite administrar y revocar los accesos individualmente.

> Las credenciales se proporcionan de forma privada y no se publican en esta Wiki.

## 9. Disponibilidad y control de costos

Debido a la utilización de créditos de AWS, se configuró EventBridge Scheduler para automatizar el encendido y apagado de la instancia Jenkins.

| Parámetro | Configuración |
|---|---|
| Encendido diario | 18:30 |
| Apagado diario | 03:30 del día siguiente |
| Zona horaria | `America/Santiago` |
| Horas diarias de funcionamiento | 9 horas |
| Horas diarias de detención | 15 horas |
| Último encendido | 18 de diciembre de 2026 |
| Último apagado | 19 de diciembre de 2026 |
| URL de acceso | https://mira-jenkins.duckdns.org/ |

Esta programación reduce un 62,5 % las horas de cómputo respecto de una instancia encendida permanentemente, permitiendo optimizar el consumo de los créditos disponibles en AWS.

El almacenamiento EBS conserva las configuraciones, credenciales e historial de Jenkins durante los períodos de detención. Los servicios Jenkins, Docker y Caddy están configurados para iniciarse automáticamente junto con el sistema operativo.

El profesor y el ayudante pueden acceder a Jenkins durante el horario establecido. En caso de requerir acceso fuera de este período, se puede coordinar el encendido extraordinario de la instancia.

### 9.1. Recuperación de eventos

Durante los períodos de indisponibilidad, Jenkins no puede recibir webhooks.

Para mitigar esta limitación, se configuró un escaneo periódico del Multibranch Pipeline cada 15 minutos. Esto permite detectar revisiones pendientes cuando la instancia vuelve a estar disponible.

El escaneo no implica ejecutar todas las pruebas cada 15 minutos, sino identificar cambios que requieran una nueva ejecución.

GitHub Actions permanece disponible independientemente del estado de la instancia Jenkins.

## 10. Coexistencia de Jenkins y GitHub Actions

Jenkins y GitHub Actions cumplen responsabilidades complementarias dentro del proyecto Mira. Ambas herramientas realizan validaciones automatizadas, pero GitHub Actions conserva la responsabilidad exclusiva del despliegue en producción.

Esta separación permite mantener operativo el proceso de CI/CD incluso durante los períodos de indisponibilidad de Jenkins, evitando dependencias innecesarias entre ambos ambientes.

Para más información, consultar [Despliegue continuo con GitHub Actions]().

## 11. Evidencias y validación final

Las evidencias de implementación consideran:

- Infraestructura Jenkins desplegada en AWS.
- Configuración del controlador y agente dedicado.
- Ejecución exitosa de 926 pruebas sobre `develop`.
- Ejecución automática del Pull Request #44.
- Publicación de resultados de Jenkins en GitHub.
- Configuración de la integración con Slack.
- Configuración de EventBridge Scheduler.

Como validación operacional final, se considera comprobar el acceso de solo lectura, la recepción de notificaciones reales en Slack y la recuperación automática de los servicios después de un ciclo de apagado y encendido.

## 12. Conclusión

La implementación permitió evolucionar desde un entorno de integración continua local y manual hacia una infraestructura dedicada en AWS, con ejecución automatizada de pruebas, integración con GitHub, notificaciones mediante Slack y mecanismos de control de disponibilidad y costos.

La solución mantiene separados los ambientes de integración continua y producción, conserva la infraestructura como código y permite revisar los resultados de forma remota.