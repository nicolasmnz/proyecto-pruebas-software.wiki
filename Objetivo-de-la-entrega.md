# Objetivo de la Entrega 1

## Objetivo general

Desarrollar e implementar una primera versión funcional de **Mira**, una plataforma web orientada a la gestión de proyectos mediante metodologías Scrum y Kanban, estableciendo la arquitectura base del sistema e implementando un módulo de administración de proyectos que permita realizar operaciones CRUD (*Create, Read, Update, Delete*), mediante la integración entre frontend, backend y base de datos.

Esta entrega busca demostrar el funcionamiento integral de la aplicación, desde las interacciones del usuario hasta la persistencia de información, garantizando una estructura modular, mantenible y preparada para la incorporación de nuevas funcionalidades.

## Objetivos específicos

1. **Establecer la arquitectura del sistema**, separando el frontend desarrollado con React y TypeScript, el backend implementado con Node.js y Express, y la persistencia de información mediante PostgreSQL.

2. **Implementar el CRUD de proyectos**, permitiendo crear, listar, consultar, editar y archivar proyectos, además de incorporar funcionalidades de búsqueda y restauración de proyectos archivados.

3. **Desarrollar una interfaz web funcional**, que permita interactuar con las operaciones implementadas mediante formularios, vistas de proyectos y componentes reutilizables, considerando también la navegación en dispositivos móviles.

4. **Integrar los componentes del sistema**, estableciendo la comunicación entre frontend y backend mediante una API REST y verificando el almacenamiento y recuperación de información desde PostgreSQL.

5. **Implementar una estrategia de pruebas automatizadas**, incorporando pruebas unitarias, de componentes, de integración y End-to-End (E2E), para verificar el comportamiento del sistema y detectar posibles regresiones.

6. **Configurar un entorno de desarrollo reproducible**, utilizando Docker y Docker Compose para facilitar la ejecución del sistema en distintos equipos.

7. **Establecer un proceso de integración continua**, mediante GitHub Actions, automatizando las verificaciones de calidad, compilación y ejecución de pruebas asociadas a los cambios del repositorio.

## Resultado esperado

Al finalizar la primera entrega, se espera disponer de una **versión funcional y verificable de Mira**, en la que un usuario pueda gestionar proyectos desde la interfaz web y comprobar que las operaciones realizadas se reflejan correctamente en la base de datos.

Adicionalmente, se busca contar con una infraestructura de desarrollo, pruebas e integración continua que permita al equipo trabajar colaborativamente, mantener la calidad del código y facilitar la evolución del sistema.

Esta primera versión constituye la base para las siguientes entregas, en las que se ampliarán las funcionalidades relacionadas con la administración de incidencias, tableros Kanban, sprints y demás herramientas de gestión de proyectos.