# Integraciones, automatización y despliegue

## Objetivo

Durante el desarrollo del proyecto se integraron distintas herramientas para mejorar la comunicación del equipo, la trazabilidad de cambios, la ejecución de pruebas y el despliegue de la aplicación.

Las principales integraciones utilizadas son:

- **Slack**
- **GitHub**
- **Jira**
- **AWS EC2**
- **Jenkins**

Estas herramientas permiten conectar el flujo de desarrollo con la gestión del proyecto, las notificaciones automáticas, la integración continua y el despliegue de la aplicación.

---

# Integración con Slack

Slack se utiliza como canal central de comunicación del equipo.

Dentro de Slack se integraron bots y notificaciones provenientes de otras herramientas utilizadas durante el desarrollo.

Las principales integraciones son:

- GitHub para actividad del repositorio.
- Jira para actividad relacionada con tareas y tickets.
- Jenkins para resultados de ejecución del pipeline.

De esta forma, el equipo puede recibir información relevante del proyecto sin necesidad de revisar manualmente cada plataforma.

```text
GitHub ─────┐
            │
Jira ───────┼──> Slack
            │
Jenkins ────┘
```

---

# Integración GitHub + Slack

Para GitHub se utilizan dos tipos de notificaciones diferentes dentro de Slack.

## Notificaciones de Pull Requests

Una integración se utiliza específicamente para informar actividad relacionada con Pull Requests.

Esto permite visualizar eventos como:

- creación de Pull Requests;
- actualizaciones en Pull Requests;
- revisiones;
- cambios de estado;
- merge de cambios.

El objetivo es facilitar el seguimiento del proceso de revisión antes de integrar código a las ramas principales.

```text
Feature Branch
      |
      v
Pull Request
      |
      v
GitHub
      |
      v
Slack
```

---

## Notificaciones de commits

Además de las notificaciones de Pull Requests, se utiliza otra integración para informar commits realizados en el repositorio.

Esto permite que el equipo tenga visibilidad sobre los cambios que se van incorporando al código.

Por lo tanto, se mantienen separados ambos tipos de eventos:

```text
GitHub
  |
  +-- Integración 1 --> Pull Requests
  |
  `-- Integración 2 --> Commits
```

Esta separación permite distinguir rápidamente entre:

- cambios enviados directamente al repositorio;
- cambios que se encuentran en proceso de revisión mediante Pull Request.

---

# Integración Jira + Slack

Jira se utiliza para la gestión del trabajo mediante tickets.

También se integró Jira con Slack para facilitar el seguimiento de las tareas del proyecto.

Esta integración permite recibir notificaciones relacionadas con la actividad de los tickets, manteniendo sincronizado el trabajo técnico con la planificación realizada por el equipo.

El flujo general es:

```text
Jira
 |
 v
Ticket
 |
 +-- Estado
 +-- Responsable
 +-- Prioridad
 +-- Story Points
 |
 v
Slack
```

Esto permite mantener mayor trazabilidad entre:

- tareas planificadas;
- desarrollo realizado;
- cambios en GitHub;
- resultados de integración continua.

---

# Relación entre Jira y GitHub

Durante el desarrollo se utiliza GitFlow y los cambios realizados en el repositorio se relacionan con tareas previamente definidas en Jira.

El flujo de trabajo utilizado puede representarse de la siguiente manera:

```text
Ticket Jira
    |
    v
Feature Branch
    |
    v
Commits
    |
    v
Pull Request
    |
    v
Revisión
    |
    v
Merge
```

Gracias a las integraciones con Slack, parte de este flujo puede ser monitoreado desde un mismo canal de comunicación.

---

# Infraestructura en AWS

Para la Entrega 3 se incorporó infraestructura en **Amazon Web Services (AWS)** utilizando instancias EC2.

Se utilizan dos instancias con responsabilidades diferentes:

1. Una EC2 destinada al despliegue de la aplicación.
2. Una EC2 independiente destinada a Jenkins.

Esta separación evita mezclar el entorno donde se ejecuta la aplicación con el entorno utilizado para integración continua y pruebas.

```text
AWS
 |
 +-- EC2 Aplicación
 |
 `-- EC2 Jenkins
```

---

# EC2 para despliegue de la aplicación

Una instancia EC2 se utiliza para mantener desplegada la aplicación.

El despliegue se encuentra automatizado para que los cambios integrados a la rama `main` puedan actualizar el proyecto desplegado.

El flujo general es:

```text
Desarrollador
     |
     v
Pull Request
     |
     v
Merge a main
     |
     v
GitHub
     |
     v
Actualización automática
     |
     v
EC2 de despliegue
     |
     v
Nueva versión de la aplicación
```

Esto permite evitar un proceso manual de actualización después de cada cambio estable.

La rama `main` representa la versión estable del proyecto, por lo que los cambios desplegados corresponden a código que ya pasó por el flujo de revisión e integración definido por el equipo.

---

# Actualización automática desde `main`

Cuando se realiza un commit o merge que actualiza la rama `main`, se ejecuta el mecanismo configurado para actualizar automáticamente la aplicación desplegada en la EC2.

El objetivo de esta automatización es mantener sincronizados:

```text
Repositorio GitHub
       |
       | main
       v
Servidor EC2
```

De esta forma, la versión disponible en el servidor se mantiene alineada con la última versión estable del repositorio.

Entre sus principales beneficios se encuentran:

- menor intervención manual;
- reducción de errores durante el despliegue;
- actualización más rápida;
- mayor consistencia entre repositorio y entorno desplegado;
- trazabilidad de la versión publicada.

---

# EC2 independiente para Jenkins

Jenkins se encuentra instalado en una segunda instancia EC2.

Esta instancia se utiliza exclusivamente para ejecutar el pipeline de integración continua del proyecto.

```text
GitHub
   |
   v
Jenkins
   |
   v
EC2 Jenkins
   |
   +-- Lint
   +-- Typecheck
   +-- Pruebas unitarias
   +-- Pruebas de integración
   +-- Pruebas E2E
   `-- Build
```

El uso de una EC2 separada permite que Jenkins disponga de su propio entorno de ejecución sin interferir con la aplicación desplegada.

---

# Separación entre despliegue y pruebas

La infraestructura fue diseñada separando las responsabilidades.

| Instancia | Responsabilidad |
|---|---|
| EC2 de aplicación | Ejecutar la versión desplegada del proyecto |
| EC2 de Jenkins | Ejecutar CI, pruebas y validaciones |

Esta separación permite:

- evitar que las pruebas afecten la aplicación desplegada;
- mantener aislados los recursos de CI;
- facilitar el diagnóstico de errores;
- administrar de forma independiente Jenkins y la aplicación;
- reducir el acoplamiento entre despliegue y testing.

---

# Jenkins e integración continua

Jenkins ejecuta automáticamente el pipeline configurado para validar el proyecto.

Dentro del proceso se consideran distintos niveles de validación, incluyendo:

- calidad de código;
- verificación de TypeScript;
- pruebas unitarias;
- pruebas de integración;
- pruebas End-to-End;
- construcción del proyecto.

El objetivo es detectar errores antes de considerar un cambio como estable.

```text
Cambio en GitHub
       |
       v
    Jenkins
       |
       v
Validaciones automáticas
       |
       +--> Correcto --> Build exitoso
       |
       `--> Error -----> Build fallido
```

---

# Jenkins + Slack

Los resultados del pipeline también se integran con Slack.

Esto permite informar al equipo cuando una ejecución:

- finaliza correctamente;
- presenta errores;
- falla durante alguna etapa del pipeline.

El flujo es:

```text
GitHub
   |
   v
Jenkins
   |
   +--> SUCCESS
   |
   `--> FAILURE
          |
          v
        Slack
```

Gracias a esto, el equipo puede reaccionar rápidamente ante fallos sin tener que revisar continuamente Jenkins.

---

# Flujo general del proyecto

La integración completa puede representarse de la siguiente forma:

```text
                         +------------------+
                         |       Jira       |
                         |     Tickets      |
                         +---------+--------+
                                   |
                                   v
                                Slack
                                   ^
                                   |
                                   |
+-------------+          +---------+--------+
| Desarrollo  |--------->|      GitHub      |
+-------------+          +---------+--------+
                                   |
                  +----------------+----------------+
                  |                                 |
                  v                                 v
              Jenkins                         Rama main
                  |                                 |
                  v                                 v
          EC2 de Jenkins                  Despliegue automático
                  |                                 |
                  v                                 v
              Pruebas                       EC2 Aplicación
                  |
                  v
               Slack
```

---

# Beneficios de las integraciones

La combinación de estas herramientas aporta varios beneficios al proyecto.

## Trazabilidad

Se puede seguir un cambio desde su planificación hasta su despliegue:

```text
Jira
 ↓
Branch
 ↓
Commit
 ↓
Pull Request
 ↓
Merge
 ↓
Jenkins
 ↓
Despliegue
```

---

## Automatización

Las tareas repetitivas se reducen mediante:

- notificaciones automáticas;
- ejecución automática de pruebas;
- actualización automática de la aplicación;
- integración entre repositorio y herramientas del equipo.

---

## Comunicación

Slack funciona como punto central para visualizar información proveniente de:

- GitHub;
- Jira;
- Jenkins.

---

## Aislamiento

La infraestructura utiliza instancias EC2 distintas para:

- aplicación desplegada;
- servidor Jenkins.

Esto ayuda a evitar que las pruebas o procesos de CI afecten directamente al entorno donde se encuentra desplegada la aplicación.

---

# Resumen de integraciones

| Herramienta | Integración | Uso |
|---|---|---|
| Slack | GitHub | Notificaciones de Pull Requests |
| Slack | GitHub | Notificaciones de commits |
| Slack | Jira | Seguimiento de tickets |
| Slack | Jenkins | Resultado del pipeline |
| GitHub | AWS EC2 | Actualización automática de la aplicación desde `main` |
| GitHub | Jenkins | Ejecución del pipeline |
| Jenkins | AWS EC2 | Jenkins alojado en una instancia independiente |
| AWS EC2 | Aplicación | Entorno de despliegue |

---

# Resultado

Con estas integraciones se logró construir un flujo de trabajo donde desarrollo, gestión, testing y despliegue se encuentran conectados.

```text
Planificación
    ↓
   Jira
    ↓
Desarrollo
    ↓
 GitHub
    ↓
  PR / Commit
    ↓
 Jenkins
    ↓
 Pruebas
    ↓
 Rama main
    ↓
 Despliegue
    ↓
 AWS EC2
```

Slack actúa como medio central de notificación durante distintas etapas del proceso.

De esta forma, el proyecto no solo cuenta con una aplicación funcional, sino también con un flujo automatizado que incorpora trazabilidad, integración continua, pruebas automáticas y despliegue en infraestructura AWS.
