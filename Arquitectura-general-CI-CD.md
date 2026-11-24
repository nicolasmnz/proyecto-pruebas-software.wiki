

## 1. Objetivo

La infraestructura CI/CD de Mira tiene como objetivo automatizar la validación del código fuente y el despliegue de la aplicación, manteniendo independientes los ambientes de integración continua y producción.

La solución utiliza GitHub como plataforma central de desarrollo, Jenkins y GitHub Actions como herramientas de automatización, y AWS como proveedor de infraestructura.

## 2. Arquitectura general

```mermaid
flowchart TD
    DEV[Equipo de desarrollo]
    GH[Repositorio GitHub]

    DEV -->|Push y Pull Requests| GH

    subgraph CI[Integración continua]
        GACI[GitHub Actions CI]

        subgraph AWS_CI[EC2 - Integración continua]
            JENKINS[Jenkins]
            AGENT[Agente Docker]
            TEST[Pruebas automatizadas]

            JENKINS --> AGENT
            AGENT --> TEST
        end
    end

    GH -->|Eventos configurados| GACI
    GH -->|Webhook HTTPS| JENKINS

    GACI -->|Resultados CI| GH
    JENKINS -->|GitHub Checks| GH

    JENKINS -->|Notificaciones| SLACK[Slack]

    EB[EventBridge Scheduler] -->|Start / Stop| AWS_CI

    ADMIN[Administrador] -->|Administración HTTPS| JENKINS
    PROF[Profesor] -->|HTTPS - Solo lectura| JENKINS
    AYUD[Ayudante] -->|HTTPS - Solo lectura| JENKINS

    subgraph CD[Despliegue continuo]
        GACD[GitHub Actions CD]

        subgraph AWS_PROD[EC2 - Producción]
            COMPOSE[Docker Compose]

            subgraph MIRA[Aplicación Mira]
                WEB[Frontend]
                API[Backend]
                DB[(PostgreSQL)]

                WEB --> API
                API --> DB
            end

            COMPOSE -->|Despliegue| MIRA
        end

        GACD -->|SSH| COMPOSE
    end

    GH -->|Push a main| GACD
    GACD -->|Resultado del despliegue| GH

    USERS[Usuarios de Mira] --> WEB
```

## 3. Componentes principales

| Componente | Responsabilidad |
|---|---|
| GitHub | Control de versiones, Pull Requests y revisión de código. |
| GitHub Actions CI | Validación automatizada del código fuente. |
| Jenkins | Integración continua mediante infraestructura propia. |
| GitHub Actions CD | Despliegue automatizado en producción. |
| AWS EC2 CI | Alojamiento del controlador y agente Jenkins. |
| AWS EC2 Producción | Alojamiento de la aplicación Mira. |
| Docker Compose | Administración de los servicios de la aplicación. |
| Slack | Comunicación de los resultados de Jenkins. |
| EventBridge Scheduler | Control de disponibilidad y consumo de créditos de EC2 Jenkins. |

## 4. Flujo de trabajo

1. El equipo desarrolla y publica cambios en GitHub.
2. Los cambios elegibles son evaluados mediante Jenkins y GitHub Actions CI.
3. Los resultados de las validaciones se publican en GitHub.
4. Jenkins comunica el resultado de sus ejecuciones mediante Slack.
5. Los Pull Requests se revisan antes de incorporar los cambios a las ramas principales.
6. Al producirse un push a `main`, GitHub Actions CD inicia el despliegue.
7. La instancia de producción actualiza el código y los contenedores de Mira.

El workflow de despliegue se activa directamente mediante cambios en `main`. Actualmente no existe una dependencia explícita entre la finalización de los workflows de CI y el workflow de CD.

## 5. Separación de ambientes

| Característica | Integración continua | Producción |
|---|---|---|
| Infraestructura | EC2 Jenkins | EC2 Mira |
| Propósito | Validar cambios | Ejecutar la aplicación |
| Datos | Temporales y de prueba | Persistentes |
| Contenedores | Generados durante cada build | Servicios permanentes |
| Automatización | Jenkins y GitHub Actions CI | GitHub Actions CD |
| Disponibilidad | Programada | Independiente del horario de Jenkins |

Esta separación evita que la ejecución de pruebas afecte directamente los servicios y datos de producción.

## 6. Decisiones de arquitectura

- Mantener GitHub como punto central de integración.
- Separar físicamente los ambientes de pruebas y producción.
- Utilizar Jenkins como plataforma de integración continua con agentes propios.
- Mantener GitHub Actions como responsable del despliegue.
- Utilizar contenedores para asegurar la reproducibilidad de los ambientes.
- Centralizar las credenciales en Jenkins Credentials y GitHub Actions Secrets.
- Implementar notificaciones automáticas mediante Slack.
- Controlar los costos de Jenkins mediante horarios automatizados.

## 7. Documentación relacionada

- [Infraestructura de integración continua — Jenkins en AWS](https://github.com/nicolasmnz/proyecto-pruebas-software/wiki/Infraestructura-de-integraci%C3%B3n-continua-%E2%80%94-Jenkins-en-AWS)
- [Despliegue continuo en AWS con GitHub Actions](https://github.com/nicolasmnz/proyecto-pruebas-software/wiki/Despliegue-continuo-con-GitHub-Actions)
- [Estrategia de pruebas]()


Cada página documenta los componentes, configuraciones y decisiones técnicas correspondientes a su ámbito.