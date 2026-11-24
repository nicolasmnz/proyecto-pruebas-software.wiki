# Problemas y pendientes de la Entrega 3

## 1. Problemas encontrados

Problemas reales que aparecieron al agregar y estabilizar las pruebas E2E, cada uno con lo que se hizo para resolverlo y su evidencia en el repositorio.

### 1.1. Una aserción E2E pasaba sin verificar nada

En «usuario edita la tarea, la asigna y luego la elimina», el test comprobaba que la ficha ya no dijera «Sin asignar» con `dialog.getByText("Sin asignar")).toHaveCount(0)`. Pero `dialog` buscaba la ficha por el título original, «Tarea con ficha», y la tarea se acababa de renombrar a «Tarea editada». Como esa ficha ya no existía, el conteo siempre daba 0 y el test pasaba sin comprobar la asignación.

Se descubrió al migrar el selector a `data-testid`: con el selector nuevo, el test falló y dejó el problema a la vista.

**Medidas adoptadas:**
- La aserción ahora busca la ficha por su título nuevo y comprueba el responsable con `task-dialog-assignee`.
- Para confirmar que la aserción verifica algo, se invirtió temporalmente: falla y recibe «Ana Torres».

**Evidencia:** PR #34 (PPDS-72).

### 1.2. Selectores que dependían de textos y de la estructura del HTML

Varios E2E localizaban elementos de formas frágiles:
- `columna.getByText("Sin elementos")`, que también coincidiría con una tarjeta titulada igual;
- resúmenes como «Mostrando 1 de 3 tareas» buscados en toda la página;
- el responsable de la ficha con `getByText("Responsable").locator("+ dd")`, que se rompe si cambia el orden del HTML;
- tarjetas contadas por su nivel de encabezado (`heading level 3`).

**Medidas adoptadas:**
- Se agregaron `data-testid` a los elementos críticos (columnas, tarjetas, formularios, diálogos, ruleta, búsqueda y listado de proyectos), con una convención común documentada en el README.
- Los specs del tablero, la ficha y la ruleta pasaron a `getByTestId`, manteniendo `getByRole` y `getByLabel` donde ya eran estables.
- Una prueba de componentes (`BoardPage.test.tsx`) comprueba los identificadores del tablero, para que un refactor que los quite falle rápido.

**Evidencia:** PR #33 (PPDS-71) y PR #34 (PPDS-72).

### 1.3. Validaciones que no muestran el mensaje esperado

Los tickets de validación pedían comprobar el mensaje de error del formulario al dejar vacío el nombre de un proyecto o el título de una tarea. En la aplicación, esos campos tienen `required`: el navegador bloquea el envío con su propio aviso antes de que el formulario muestre su mensaje. El mensaje del formulario solo aparece cuando el campo tiene únicamente espacios.

Además, comprobar «no se envió nada» con un contador de peticiones podía pasar aunque el contador no registrara nada.

**Medidas adoptadas:**
- El caso vacío comprueba la validación del navegador (`validity.valueMissing`). El caso de solo espacios comprueba el mensaje del formulario.
- Al final de cada spec se corrige el valor y se comprueba que el contador registra exactamente 1 envío. Eso demuestra que el contador funciona y que los «0 envíos» anteriores sí prueban algo.
- Para el límite de 150 caracteres del nombre, un caso quita el `maxlength` del campo y comprueba que la API también lo rechaza.

**Evidencia:** PR #36 (PPDS-76) y PR #37 (PPDS-77).

### 1.4. Dos botones con la misma etiqueta

En el listado de proyectos sin resultados hay dos botones «Limpiar búsqueda»: la X del buscador y el botón del mensaje. Buscarlo por rol en toda la página era ambiguo.

**Medidas adoptadas:** el test busca el botón dentro del mensaje de «sin resultados» (`projects-no-results`).

**Evidencia:** PR #40 (PPDS-79).

### 1.5. Un cambio fusionado en la rama equivocada

El PR que agregaba `BASE_URL` a la configuración de Playwright se fusionó hacia `main` en vez de `develop`. Se revirtió, y el cambio se volvió a incorporar en `develop` en un PR posterior.

**Medidas adoptadas:**
- Revertir el PR y reintroducir el cambio en `develop`.
- Revisar la rama base de cada PR antes de fusionarlo.

**Evidencia:** PR #29 (fusionado en `main`), PR #30 (revert) y commit `4e186fb`, dentro del PR #38.

### 1.6. Documentación desactualizada respecto del código

- La guía de Jenkins y la estrategia de pruebas se movieron a la Wiki, pero el README seguía enlazando la carpeta `docs/`, que ya no existía: los enlaces daban 404.
- El total de pruebas aparecía en varios lugares con cifras distintas: 280 en la Wiki; 908 casos con 38 E2E en la sección de Jenkins del README, y 47 E2E en su tabla de pruebas.

**Medidas adoptadas:**
- Los enlaces del README apuntan a las páginas de la Wiki.
- El README tiene una sola tabla con el total de pruebas, con la fecha y el commit de la ejecución de la que sale. El resto del README enlaza a ella.
- La Wiki aclara que las 280 pruebas son la evidencia de la Entrega 2.

**Evidencia:** PR #31 (PPDS-88) y PR #41 (PPDS-89).

### 1.7. Ramas generadas con IA que no se podían subir directamente

La integración de Claude no tenía permiso de escritura en el repositorio ni en la Wiki. Los cambios generados con IA se entregaban como parches y un integrante los aplicaba (`git am`), los subía y abría el PR. La documentación de la Wiki se pegaba desde el editor web.

**Medidas adoptadas:** cada cambio siguió el mismo flujo que el resto del código: una rama por ticket, un PR hacia `develop`, CI y revisión antes de fusionar. El uso de IA está declarado en la sección «Uso de IA» del README.

### 1.8. Slack, webhook y Jenkins

### Exposición de Jenkins

**Problema:** Jenkins se ejecutaba localmente, dificultando la recepción de webhooks, el acceso externo y la disponibilidad independiente del equipo de un integrante.

**Solución:** Se implementó Jenkins en una instancia AWS EC2 independiente del ambiente de producción de Mira, utilizando:

- Elastic IP y DuckDNS para disponer de una dirección estable.
- Caddy como proxy inverso con HTTPS.
- Autenticación mediante una matriz de permisos y una cuenta de solo lectura para el profesor.
- Un agente Docker dedicado para la ejecución de pruebas.
- AWS EventBridge Scheduler para controlar los horarios de funcionamiento y el consumo de créditos.

**Resultado:** Jenkins dispone de una infraestructura en la nube con acceso remoto autenticado y capacidad para recibir eventos externos mediante HTTPS.

#### Integración de webhooks con GitHub — PPDS-46

**Problema:** El pipeline inicial estaba asociado a una rama específica y requería ejecución manual. Posteriormente, el descubrimiento indiscriminado de ramas generó trabajos innecesarios en la cola de ejecución.

**Solución:** Se configuró una GitHub App y un Multibranch Pipeline, incorporando:

- Webhooks para eventos `push` y `pull_request`.
- Descubrimiento limitado a `main`, `develop` y Pull Requests internos.
- Publicación de resultados mediante GitHub Checks.
- Escaneo periódico cada 15 minutos para recuperar cambios realizados durante períodos de indisponibilidad.

**Resultado:** Se automatizó la ejecución de pipelines y la publicación de resultados en GitHub. La implementación se comprobó mediante 926 pruebas exitosas en `develop` y la ejecución automática del Pull Request #44.

### Integración de notificaciones con Slack — PPDS-45

**Problema:** Los integrantes debían consultar manualmente Jenkins para conocer los resultados de las ejecuciones.

**Solución:** Se integró una aplicación personalizada de Slack mediante el plugin Slack Notification, considerando:

- Un canal dedicado (`#jenkins`).
- Almacenamiento seguro del token mediante Jenkins Credentials.
- Notificaciones automáticas desde el Jenkinsfile.
- Información del resultado, rama, PR, commit, duración y enlace a la ejecución.

**Resultado:** Se incorporó un mecanismo centralizado de notificaciones para comunicar al equipo el estado de los pipelines, sin necesidad de consultar manualmente Jenkins.

### 1.9. Datos y variables de las pruebas E2E

### 1.9 Timeout en la prueba de navegación de vistas principales

**Problema:**  
Inicialmente se implementó una única prueba E2E que recorría de forma secuencial todas las vistas principales de la aplicación: Proyectos, detalle de proyecto, Tablero, Épicas, Sprints, Panel del proyecto, Mis tareas y Configuración.

Al concentrar todo el recorrido en un solo test, la ejecución podía superar el tiempo máximo configurado por Playwright. Además, si una de las vistas demoraba en cargar o fallaba, se interrumpía el recorrido completo y era más difícil identificar qué página había producido el problema.

**Solución:**  
Se dividió el escenario en varias pruebas E2E independientes, utilizando un test para cada vista principal.

Cada prueba realiza las siguientes validaciones:

- Accede directamente a la vista correspondiente.
- Espera que se muestre su encabezado principal.
- Registra errores producidos durante la navegación.
- Detecta errores JavaScript no controlados mediante `pageerror`.
- Detecta respuestas HTTP con estado `5xx`.
- Falla únicamente el caso correspondiente si una vista presenta problemas.

De esta forma, una falla en una página no impide ejecutar las pruebas de las demás vistas.

**Resultado:**  
La división de la prueba permitió reducir los problemas de timeout y mejorar la identificación de errores en los reportes de Playwright.

En lugar de obtener un único resultado para todo el recorrido, ahora el reporte identifica cada vista individualmente, por ejemplo:

```text
✓ carga la vista de Proyectos sin errores
✓ carga el detalle de un proyecto sin errores
✓ carga el Tablero sin errores
✓ carga la vista de Épicas sin errores
✓ carga la vista de Sprints sin errores
✓ carga el Panel del proyecto sin errores
✓ carga Mis tareas sin errores
✓ carga Configuración sin errores
```
---

## 2. Pendientes y mejoras futuras

Estado al 20-11-2026.

### 2.1. Pendientes de la entrega

| Pendiente | Ticket | Por qué importa |
|---|---|---|
| Notificaciones de éxito y fallo en Slack | PPDS-45 | Requisito del Definition of Done |
| Ejecución automática del pipeline con cada push (webhook) | PPDS-46 | Requisito del Definition of Done |
| Build de Jenkins en verde y en rojo como evidencia | PPDS-47 | El DoD pide evidencia de ejecución y que el pipeline falle si falla un E2E |
| Captura y video de Playwright cuando un test falla | PPDS-63 | Recomendación del Anexo A del enunciado |
| Detectar y corregir tests inestables en Jenkins | PPDS-73, PPDS-74 | En CI, los reintentos pueden ocultar fallos intermitentes |

### 2.2. Mejoras futuras

- **Mensaje de error de la API.** Si un nombre de proyecto supera los 150 caracteres sin pasar por el límite del campo, el usuario ve el mensaje técnico de la API («name no puede superar 150 caracteres»). Sería mejor un texto como «El nombre no puede superar 150 caracteres».
- **Estado del build de Jenkins en los PR** (PPDS-61). Hoy los checks de los PR los publica GitHub Actions.
- **Más navegadores.** Los E2E corren solo en Chromium; se podrían agregar Firefox y WebKit.
- **Campo de estimación en Jira.** El proyecto no tiene activado un campo de Story Points ni de horas: las estimaciones están en la descripción de cada ticket.
