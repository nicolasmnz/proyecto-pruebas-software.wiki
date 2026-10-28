<html>
<body>
<!--StartFragment--><html><head></head><body><h2><span>Cambios realizados</span></h2><p><span>Para esta segunda entrega se incorporaron dos nuevas funcionalidades al sistema: </span><strong><span>gestión de Sprints</span></strong><span> y </span><strong><span>gestión de Épicas</span></strong><span>. Ambas se integraron manteniendo la arquitectura existente del backend:</span></p><pre><code><span>Route → Controller → Repository → PostgreSQL</span></code></pre><p><span>El objetivo fue reutilizar el modelo de datos definido anteriormente y evitar duplicar entidades que ya se encontraban contempladas en el esquema.</span></p><h3><span>Gestión de Sprints</span></h3><p><span>La funcionalidad de Sprints utiliza la tabla </span><code><span>sprints</span></code><span> existente en PostgreSQL. Se incorporaron operaciones para crear, listar, consultar, modificar y eliminar Sprints asociados a un proyecto.</span></p><p><span>Un Sprint puede encontrarse en los estados:</span></p><ul><li><p><code><span>PLANNED</span></code></p></li><li><p><code><span>ACTIVE</span></code></p></li><li><p><code><span>COMPLETED</span></code></p></li><li><p><code><span>CANCELLED</span></code></p></li></ul><p><span>También se agregó la posibilidad de asociar un Work Item a un Sprint mediante el campo </span><code><span>sprint_id</span></code><span>.</span></p><pre><code><span>Work Item
    │
    ├── sprint_id = UUID → pertenece a un Sprint
    │
    └── sprint_id = NULL → pertenece al Backlog</span></code></pre><p><span>Antes de realizar la asociación se valida que el Sprint exista y pertenezca al mismo proyecto que el Work Item.</span></p><p><span>También se incorporaron validaciones de fechas para impedir que la fecha de término sea anterior a la fecha de inicio del Sprint.</span></p><h3><span>Gestión de Épicas</span></h3><p><span>Las Épicas no fueron implementadas mediante una tabla independiente. En su lugar, se reutilizó la tabla </span><code><span>work_items</span></code><span>, donde una Épica corresponde a:</span></p><pre><code><span>type = 'EPIC'</span></code></pre><p><span>De esta manera se mantiene un único modelo para los distintos tipos de elementos de trabajo:</span></p><pre><code><span>work_items
├── EPIC
├── STORY
├── TASK
└── BUG</span></code></pre><p><span>Se incorporaron operaciones para crear, listar, consultar, editar y archivar Épicas.</span></p><p><span>Además, los Work Items pueden asociarse a una Épica utilizando el campo </span><code><span>parent_id</span></code><span>:</span></p><pre><code><span>Épica
  │
  ├── Historia
  ├── Tarea
  └── Bug</span></code></pre><p><span>La asociación valida que:</span></p><ul><li><p><span>la Épica exista;</span></p></li><li><p><span>pertenezca al mismo proyecto;</span></p></li><li><p><span>el elemento padre sea realmente de tipo </span><code><span>EPIC</span></code><span>;</span></p></li><li><p><span>una Épica no pueda asociarse como hija de otra Épica.</span></p></li></ul><p><span>También es posible remover la asociación enviando </span><code><span>epicId = null</span></code><span>.</span></p><div><hr></div><h2><span>Nuevos endpoints</span></h2><h3><span>Sprints</span></h3>
Método | Endpoint | Descripción
-- | -- | --
GET | /api/projects/:id/sprints | Listar Sprints de un proyecto
GET | /api/projects/:id/sprints/:sprintId | Obtener detalle de un Sprint
POST | /api/projects/:id/sprints | Crear Sprint
PUT | /api/projects/:id/sprints/:sprintId | Modificar Sprint
DELETE | /api/projects/:id/sprints/:sprintId | Eliminar Sprint
PATCH | /api/projects/:id/work-items/:itemId/sprint | Asignar Work Item a Sprint o devolverlo al Backlog

<div><hr></div><h2><span>Consideraciones de implementación</span></h2><p><span>Se mantuvo la nomenclatura existente de rutas del proyecto utilizando </span><code><span>:id</span></code><span> como identificador del proyecto para evitar modificar endpoints previamente implementados.</span></p><p><span>Las nuevas rutas de asociación fueron incorporadas al router de Work Items:</span></p><pre><code><span>PATCH /api/projects/:id/work-items/:itemId/sprint
PATCH /api/projects/:id/work-items/:itemId/epic</span></code></pre><p><span>Para las pruebas unitarias se utilizan </span><code><span>jest.mock()</span></code><span> y </span><code><span>jest.MockedFunction</span></code><span>, de forma consistente con la configuración actual de Jest y TypeScript del proyecto.</span></p><p><span>Los datos utilizados en las pruebas de integración son preparados antes de los casos de prueba, reduciendo la dependencia del estado previo de la base de datos y permitiendo ejecuciones repetibles.</span></p><div><hr></div><h2><span>Resultado</span></h2><p><span>Con estos cambios el sistema incorpora soporte backend para dos nuevas funcionalidades principales:</span></p><pre><code><span>Gestión de Sprints
        +
Gestión de Épicas
        ↓
Organización más completa
del trabajo del proyecto</span></code></pre><p><span>Las pruebas unitarias permiten validar la lógica de negocio de forma aislada, mientras que las pruebas de integración comprueban el funcionamiento real de los nuevos endpoints junto con Express, los repositories y PostgreSQL.</span></p></body></html><!--EndFragment-->
</body>
</html>