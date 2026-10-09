# Supuestos y dependencias — Entrega 1

## 1. Consideraciones generales

El enunciado del proyecto **Mira: Gestión de Proyectos Scrum y Kanban** establece los requerimientos funcionales generales de una plataforma colaborativa para la administración de proyectos, tareas, usuarios y metodologías ágiles.

Debido a la amplitud del sistema propuesto, para la primera entrega se definió un alcance inicial centrado en la **implementación del CRUD de proyectos**, la arquitectura base de la aplicación y la configuración de su infraestructura de desarrollo y pruebas.

Los siguientes supuestos y dependencias corresponden a decisiones adoptadas por el equipo para esta primera versión. No representan restricciones adicionales establecidas explícitamente por el enunciado.

---

## 2. Supuestos de la Entrega 1

### 2.1. Alcance funcional incremental

Se considera que la plataforma será desarrollada de manera progresiva durante las distintas entregas del proyecto.

La Entrega 1 contempla principalmente la administración de proyectos, mientras que otras funcionalidades solicitadas en el enunciado, como la gestión de incidencias, tableros Kanban, sprints, roles y permisos, serán abordadas en futuras iteraciones.

La existencia de rutas o estructuras preliminares de estos módulos no implica que sus funcionalidades estén completamente implementadas.

### 2.2. Identificación temporal del usuario

Para permitir la creación de proyectos mientras se completa el sistema de autenticación, se utiliza un usuario de referencia previamente registrado en la base de datos.

Este usuario permite asociar un proyecto a un creador mediante el campo `created_by`.

Se asume que dicho usuario existe en los datos iniciales del entorno utilizado.

Esta solución es **temporal** y deberá reemplazarse por la identificación del usuario autenticado cuando se implemente la gestión completa de sesiones y permisos.

### 2.3. Archivado lógico de proyectos

Se adoptó como criterio que eliminar un proyecto desde la interfaz no implique necesariamente su eliminación física de PostgreSQL.

En su lugar, la operación marca el proyecto como archivado, permitiendo su recuperación posterior.

Esto permite conservar información y representa una decisión de diseño del equipo para el CRUD inicial.

### 2.4. Entorno local de ejecución

Se considera que la aplicación será ejecutada y validada inicialmente en un entorno de desarrollo local mediante Docker Compose.

La primera entrega no contempla como requisito propio un despliegue productivo, infraestructura en la nube o mecanismos de alta disponibilidad.

La ejecución local permite validar la integración de los componentes desarrollados.

### 2.5. Datos iniciales y de prueba

Se contempla la utilización de datos iniciales para facilitar las pruebas de las funcionalidades implementadas.

Estos datos no representan información productiva y pueden ser modificados o restablecidos durante el desarrollo.

Para las pruebas de integración se utiliza una base PostgreSQL independiente, evitando afectar los datos del entorno principal.

### 2.6. Funcionalidades complementarias

La interfaz de administración de proyectos se implementa como base para las funcionalidades posteriores de Mira.

Se considera que los proyectos creados podrán incorporar en futuras entregas elementos de trabajo, responsables, sprints y tableros Kanban, conforme a los requerimientos generales del enunciado.

---

## 3. Dependencias técnicas

Para ejecutar correctamente la primera entrega es necesario contar con las siguientes herramientas y componentes.

| Dependencia | Propósito |
|---|---|
| Node.js 24 | Ejecutar el entorno JavaScript y los comandos de desarrollo. |
| npm | Instalar y administrar las dependencias del repositorio. |
| Docker y Docker Compose | Ejecutar los servicios de manera reproducible. |
| PostgreSQL | Almacenar usuarios, proyectos y demás entidades. |
| React y Vite | Ejecutar y construir el frontend. |
| Express | Proporcionar la API REST utilizada por el frontend. |
| Variables de entorno | Configurar conexiones, puertos y parámetros de ejecución. |

Las dependencias de JavaScript se encuentran declaradas en los archivos `package.json` de los distintos workspaces del repositorio.

### 3.1. Dependencia entre servicios

El funcionamiento del sistema requiere la comunicación entre los siguientes componentes:

```text
Frontend (React)
       |
       | HTTP / REST
       v
Backend (Express)
       |
       | pg
       v
PostgreSQL
```

El frontend depende de la disponibilidad del backend para realizar operaciones sobre los proyectos.

A su vez, el backend depende de PostgreSQL para consultar y persistir la información.

Por lo tanto, el funcionamiento completo del CRUD requiere que los servicios estén correctamente configurados y disponibles.

### 3.2. Inicialización de PostgreSQL

La aplicación requiere que la base de datos contenga las tablas y relaciones definidas en:

```text
apps/api/bd/schema.sql
```

Además, determinados flujos de la primera entrega requieren la existencia de usuarios válidos para asociarlos como creadores de proyectos.

El archivo `seed.sql` permite preparar datos iniciales para el entorno de desarrollo.

Se debe considerar que los scripts de inicialización de PostgreSQL ejecutados mediante Docker solamente se aplican automáticamente cuando se inicializa un volumen de datos vacío.

### 3.3. Configuración de variables de entorno

Antes de ejecutar la aplicación, es necesario configurar las variables de entorno correspondientes.

La configuración inicial puede generarse utilizando:

```bash
cp .env.example .env
```

Estas variables permiten definir los parámetros de conexión a PostgreSQL y la configuración de comunicación entre frontend y backend.

Además, el origen del frontend debe ser consistente con la configuración CORS de la API.

---

## 4. Dependencias para ejecutar las pruebas

La primera entrega incorpora diferentes niveles de pruebas automatizadas, cada uno con requisitos particulares.

| Tipo de prueba | Dependencias necesarias |
|---|---|
| Unitarias del backend | Node.js, npm y Jest. |
| Componentes del frontend | Vitest, React Testing Library y jsdom. |
| Integración | Jest, Supertest y PostgreSQL de pruebas. |
| End-to-End | Playwright, Chromium y los servicios completos de la aplicación. |

### 4.1. Pruebas de integración

Las pruebas de integración requieren una base de datos independiente denominada:

```text
proyecto_pruebas_test
```

Esta se configura mediante:

```text
compose.test.yml
```

Para levantarla:

```bash
docker compose -f compose.test.yml up -d --wait
```

Posteriormente:

```bash
npm run test:integration
```

### 4.2. Pruebas End-to-End

Las pruebas E2E dependen de la disponibilidad simultánea del frontend, el backend y PostgreSQL.

Los servicios pueden levantarse mediante:

```bash
docker compose up -d --build
```

Una vez disponibles:

```bash
npm run test:e2e
```

Las pruebas se ejecutan mediante Playwright utilizando Chromium.

---

## 5. Dependencias del proceso de desarrollo

Además de las dependencias técnicas, se establecieron herramientas para organizar y verificar el desarrollo colaborativo.

| Herramienta | Uso dentro del proyecto |
|---|---|
| Git | Control de versiones del código fuente. |
| GitHub | Repositorio y revisión de cambios mediante Pull Requests. |
| Jira | Organización y seguimiento de las tareas e incidencias del equipo. |
| GitHub Actions | Ejecución automatizada de verificaciones de calidad y pruebas. |
| GitHub Wiki | Documentación técnica y evidencia de las entregas. |

Estas herramientas forman parte del proceso de desarrollo y seguimiento, pero no son dependencias de ejecución del CRUD de proyectos.

---

## 6. Limitaciones y dependencias pendientes

La primera entrega establece una base funcional para Mira, pero existen funcionalidades cuya implementación dependerá del trabajo realizado en las siguientes iteraciones.

Entre ellas se consideran:

- Sustituir la identificación temporal de usuarios por mecanismos de autenticación y sesión integrados con el frontend.
- Implementar la gestión de roles y permisos para controlar el acceso a proyectos y operaciones.
- Incorporar la administración completa de elementos de trabajo, incluyendo tareas, historias de usuario, bugs y épicas.
- Desarrollar los tableros Kanban y los mecanismos de transición entre estados.
- Incorporar la planificación de sprints y la administración del backlog.
- Ampliar las funcionalidades de colaboración, comentarios e historial de actividad.

Estas funcionalidades forman parte del alcance general planteado para Mira, pero no se consideran completadas por la implementación inicial del CRUD de proyectos.

---

## 7. Conclusión

La Entrega 1 de Mira se desarrolló bajo el supuesto de una implementación incremental, priorizando el módulo de gestión de proyectos y la infraestructura necesaria para su funcionamiento.

Las principales dependencias corresponden a la disponibilidad del backend, PostgreSQL, la configuración del entorno y las herramientas utilizadas para realizar pruebas automatizadas.

La separación de responsabilidades, el uso de Docker y la integración continua permiten mantener una base reproducible sobre la cual incorporar progresivamente las demás funcionalidades definidas en el enunciado del proyecto.