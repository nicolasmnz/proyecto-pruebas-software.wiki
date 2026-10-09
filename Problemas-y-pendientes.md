
## 1. Problemas encontrados

Durante el desarrollo de la primera entrega de **Mira** se presentaron distintas dificultades relacionadas con las herramientas de trabajo, la coordinación del equipo y la configuración de las pruebas automatizadas.

### 1.1. Interrupción del servicio de GitHub

Durante el desarrollo se presentó una interrupción temporal en la disponibilidad de GitHub, lo que dificultó el acceso al repositorio remoto y la realización de operaciones como `push`, `pull` y la revisión de Pull Requests.

Esta situación afectó la continuidad del flujo de trabajo colaborativo, debido a la dependencia del equipo respecto de GitHub para integrar y revisar los cambios.

**Medidas adoptadas:**
- Continuar con las actividades que podían desarrollarse localmente.
- Retomar la sincronización e integración de cambios una vez restablecido el servicio.

**Evidencia:**

<img width="1202" height="660" alt="Interrupción del servicio de GitHub" src="https://github.com/user-attachments/assets/71e5a75f-dfe5-4f0a-b010-d9bede868ca4" />

### 1.2. Implementación del flujo de trabajo colaborativo y distribución de responsabilidades

Inicialmente, se presentaron dificultades para establecer y aplicar un flujo de trabajo que permitiera distribuir adecuadamente las responsabilidades de los integrantes del equipo.

Fue necesario coordinar la asignación de tareas, la utilización de ramas de desarrollo y los procedimientos para revisar e integrar los cambios realizados.

**Medidas adoptadas:**
- Definición de responsabilidades dentro del equipo.
- Organización y seguimiento de tareas mediante Jira.
- Adopción de un flujo de trabajo basado en GitFlow.
- Utilización de ramas de desarrollo y Pull Requests para integrar los cambios.

Estas medidas permitieron establecer un proceso de desarrollo más estructurado y mejorar la coordinación entre los integrantes.

### 1.3. Configuración de las pruebas automatizadas

Una de las principales dificultades técnicas fue la configuración de los distintos entornos de pruebas, debido a la necesidad de integrar varias herramientas y garantizar la disponibilidad de sus dependencias.

Entre los problemas identificados se encontraron la configuración de variables de entorno, el aislamiento de PostgreSQL, la ejecución de pruebas de componentes y la comunicación entre frontend y backend durante las pruebas End-to-End.

**Medidas adoptadas:**
- Configuración de Jest para las pruebas del backend.
- Incorporación de Vitest y React Testing Library para las pruebas de componentes.
- Creación de una base de datos PostgreSQL independiente para las pruebas de integración.
- Configuración de Playwright para automatizar los flujos completos de usuario.
- Corrección de problemas de rutas, configuración CORS y preparación de los servicios.
- Integración de las pruebas automatizadas en GitHub Actions.

Como resultado, se estableció una infraestructura de pruebas reproducible, tanto en el entorno local como en el proceso de integración continua.

### 1.4. Dificultades para mantener el flujo de trabajo propuesto

Durante la implementación se presentaron dificultades para aplicar consistentemente las prácticas definidas para el desarrollo colaborativo.

En particular, fue necesario adaptarse a la utilización de ramas por funcionalidad, la asociación de cambios con incidencias de Jira, la revisión mediante Pull Requests y la ejecución de verificaciones antes de integrar código.

**Medidas adoptadas:**
- Estandarización de la nomenclatura de ramas y Pull Requests.
- Incorporación de verificaciones automáticas mediante GitHub Actions.
- Uso de las ramas `develop` y `main` para diferenciar el desarrollo de las versiones entregadas.
- Mayor coordinación del equipo para realizar integraciones y resolver conflictos.

Estas dificultades representaron un proceso de adaptación a las herramientas y metodologías utilizadas, permitiendo identificar oportunidades de mejora para las siguientes entregas.

---

## 2. Pendientes y mejoras futuras

Al finalizar la primera entrega, el sistema cuenta con una base funcional para la gestión de proyectos. Sin embargo, existen funcionalidades y mejoras que deberán desarrollarse en las siguientes iteraciones.

| Pendiente | Descripción | Prioridad propuesta |
|---|---|---|
| Integración completa de autenticación | Vincular el frontend con el mecanismo de autenticación del backend y reemplazar la identificación temporal de usuarios. | Alta |
| Gestión de roles y permisos | Implementar los controles de acceso y las operaciones permitidas para los distintos roles de usuario. | Alta |
| Gestión de incidencias | Desarrollar las funcionalidades necesarias para crear, consultar, modificar y administrar elementos de trabajo. | Alta |
| Tablero Kanban | Implementar la visualización y gestión de tareas mediante columnas y estados. | Alta |
| Gestión de sprints | Incorporar funcionalidades de planificación y seguimiento de sprints. | Media |
| Ampliación de pruebas | Incorporar nuevos casos de prueba para las funcionalidades futuras y fortalecer la cobertura de casos excepcionales. | Media |
| Mejora del flujo colaborativo | Consolidar los procedimientos de asignación, revisión y seguimiento de tareas mediante Jira y GitHub. | Media |
| Actualización continua de la documentación | Mantener la Wiki y el README alineados con los cambios y funcionalidades incorporadas. | Media |

*Las prioridades indicadas son una propuesta de planificación y deberán ser validadas por el equipo en su minuto*

---
