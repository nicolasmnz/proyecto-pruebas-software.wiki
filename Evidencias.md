# Evidencias — Entrega 1

## 1. Descripción general

Esta sección reúne las evidencias correspondientes a la **primera entrega de Mira**, con el propósito de respaldar las funcionalidades implementadas, las pruebas realizadas y el proceso de desarrollo colaborativo.

Las evidencias incluyen registros de funcionamiento de la aplicación, resultados de integración continua, Pull Requests, incidencias de Jira y la publicación de la versión entregada.

---

## 2. Evidencia funcional del sistema

Se presentan capturas de pantalla que permiten verificar el funcionamiento de las principales operaciones del módulo de gestión de proyectos.

| Funcionalidad | Evidencia | Descripción |
|---|---|---|
| Listado de proyectos | [Captura del listado](https://github.com/user-attachments/assets/c50ff202-7e14-43ce-b89c-6d894c6512bf) | Visualización de los proyectos registrados en el sistema. |
| Creación de proyectos | [Captura del formulario](
https://github.com/user-attachments/assets/0114236f-4073-4c2c-bdb8-37ff9b368cee
) | Formulario que permite crear un proyecto. |
| Detalle del proyecto | [Captura del detalle](
https://github.com/user-attachments/assets/9a0b90a8-d41e-4491-b9e5-5535f26400ff
) | Visualización de la información de un proyecto seleccionado. |
| Edición de proyectos | [Captura de edición](https://github.com/user-attachments/assets/0afacc60-1cac-460e-87d4-5f7c77c260ef) | Modificación de los datos de un proyecto existente. |
| Archivado y restauración | [Captura de archivados](<https://github.com/user-attachments/assets/37a888da-784b-4ca5-8147-52cd0fb55d81) | Consulta y recuperación de proyectos archivados. |

### Flujo de creación de proyectos

Como evidencia del funcionamiento integrado del CRUD, se verificó el siguiente flujo:

```text
Formulario de creación
        ↓
Envío de datos a la API
        ↓
Respuesta 201 Created
        ↓
Persistencia en PostgreSQL
        ↓
Redirección al proyecto creado
```

Este flujo permite comprobar la comunicación entre el frontend, la API REST y la base de datos.

---

## 3. Evidencia de pruebas automatizadas

Para respaldar la calidad de la implementación se incorporaron pruebas unitarias, de componentes, de integración y End-to-End.

### 3.1. Pruebas ejecutadas

| Tipo | Herramientas | Evidencia |
|---|---|---|
| Unitarias | Jest | 
| Componentes | Vitest + React Testing Library | 
| Integración | Jest + Supertest + PostgreSQL |
| End-to-End | Playwright |
| Calidad y compilación | ESLint, TypeScript y Vite | 

Los resultados se detallan en el panel de [GitHub Actions](https://github.com/nicolasmnz/proyecto-pruebas-software/actions/runs/37885018621)
### 3.2. Integración continua

Se configuró un pipeline de GitHub Actions que ejecuta automáticamente las verificaciones correspondientes al proyecto.

El pipeline contiene tres etapas principales:

```text
Quality checks
      ↓
Integration tests
      ↓
E2E tests
```

**Evidencia:** 

<img width="1544" height="251" alt="image" src="https://github.com/user-attachments/assets/c26c564c-c1ef-40d9-9ca0-21e4d07cbd85" />


---

## 4. Evidencia de gestión y desarrollo colaborativo

### 4.1. Seguimiento mediante Jira

Se utilizó Jira para organizar las funcionalidades, distribuir responsabilidades y dar seguimiento al avance del equipo.

Las incidencias permiten mantener trazabilidad entre las tareas planificadas y los cambios implementados en el repositorio.

**Evidencia:** [Tablero del proyecto en Jira](https://pruebassoftware20262tmr.atlassian.net/jira/software/projects/PPDS/boards/34?filter=&groupBy=none)

<img width="1920" height="831" alt="image" src="https://github.com/user-attachments/assets/b2f44ba3-7590-41e4-bcba-86e5bea6c269" />

### 4.2. Pull Requests

El desarrollo se realizó utilizando ramas de trabajo y Pull Requests para integrar los cambios.

Los Pull Requests permiten consultar las modificaciones realizadas, las revisiones y las verificaciones automatizadas asociadas.

| Pull Request | Enlace |
|---|---|
| PR #8 | [Ver PR #8](https://github.com/nicolasmnz/proyecto-pruebas-software/pull/8) |
| PR #7 | [Ver PR #7](https://github.com/nicolasmnz/proyecto-pruebas-software/pull/7) |
| PR #6 | [Ver PR #6](https://github.com/nicolasmnz/proyecto-pruebas-software/pull/6) |
| PR #5 | [Ver PR #5](https://github.com/nicolasmnz/proyecto-pruebas-software/pull/5) |
| PR #4 | [Ver PR #4](https://github.com/nicolasmnz/proyecto-pruebas-software/pull/4) |
| PR #3 | [Ver PR #3](https://github.com/nicolasmnz/proyecto-pruebas-software/pull/3) |
| PR #2 | [Ver PR #2](https://github.com/nicolasmnz/proyecto-pruebas-software/pull/2) |
| PR #1 | [Ver PR #1](https://github.com/nicolasmnz/proyecto-pruebas-software/pull/1) |

Estos registros permiten verificar el historial de integración de los cambios incorporados a la primera versión.



---

