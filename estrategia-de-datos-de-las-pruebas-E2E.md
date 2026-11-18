# Estrategia de datos para pruebas E2E

## Objetivo

Las pruebas End-to-End necesitan ejecutarse sobre un conjunto de datos conocido y reproducible.  
Para ello, el proyecto utiliza una estrategia basada en:

- una base de datos exclusiva para E2E;
- carga de esquema y `seed`;
- aislamiento respecto de las pruebas de integración;
- creación y eliminación de contenedores y volúmenes por build;
- una sesión autenticada compartida entre los distintos specs;
- combinación de datos fijos del `seed` y datos creados específicamente por cada prueba.

Esta estrategia permite que los tests E2E puedan ejecutarse de forma repetible tanto en Jenkins como en entornos locales controlados.

---

# Bases de datos utilizadas en CI

En Jenkins se utilizan bases de datos separadas para las pruebas de integración y las pruebas E2E.

## `db-test`

`db-test` corresponde a la base utilizada por las pruebas de integración.

Características:

- se utiliza exclusivamente para pruebas de integración;
- carga el esquema de la aplicación;
- no utiliza el `seed` de datos de ejemplo;
- las pruebas preparan los datos que necesitan;
- está aislada de la base usada por E2E.

Su objetivo es permitir que las pruebas de integración controlen completamente el estado inicial de la base.

```text
Pruebas de integración
        |
        v
     db-test
        |
        `-- schema
```

---

## `db-e2e`

`db-e2e` corresponde a la base utilizada por las pruebas End-to-End.

Características:

- se utiliza exclusivamente durante la ejecución E2E;
- carga el esquema de la aplicación;
- carga además el `seed` del proyecto;
- contiene usuarios y proyectos de ejemplo necesarios para ciertos flujos E2E;
- está completamente separada de `db-test`.

```text
Pruebas E2E
    |
    v
 db-e2e
    |
    |-- schema
    `-- seed
```

Por lo tanto, las pruebas de integración y las pruebas E2E no comparten estado:

```text
                 Jenkins
                    |
          +---------+---------+
          |                   |
          v                   v
      Integración             E2E
          |                   |
          v                   v
       db-test              db-e2e
          |                   |
       schema           schema + seed
```

Esta separación evita que una prueba de integración pueda modificar datos que luego sean necesarios para una prueba E2E, y viceversa.

---

# Ciclo de vida de los datos en Jenkins

Cada build de Jenkins crea su propio entorno de pruebas.

Durante el build se levantan los contenedores y volúmenes necesarios para ejecutar las pruebas.

De manera simplificada:

```text
Inicio del build
      |
      v
Crear contenedores y volúmenes
      |
      +------------------+
      |                  |
      v                  v
   db-test             db-e2e
      |                  |
   schema          schema + seed
      |                  |
      v                  v
Integración             E2E
      |                  |
      +--------+---------+
               |
               v
 Finalización del build
               |
               v
Eliminar contenedores y volúmenes
```

Esto permite que cada build comience desde un estado conocido y evita depender de datos dejados por ejecuciones anteriores.

En consecuencia:

- un build no reutiliza los datos persistidos por un build anterior;
- los volúmenes utilizados durante la ejecución son temporales para ese build;
- el `seed` de E2E vuelve a cargarse al crear el entorno correspondiente;
- los datos generados por los tests desaparecen al finalizar el entorno.

Esta estrategia mejora la reproducibilidad de la suite y reduce errores causados por estado residual.

---

# Estrategia de autenticación E2E

La autenticación no se repite desde cero en cada spec.

Playwright utiliza un archivo de preparación:

```text
tests/e2e/auth.setup.ts
```

Este setup inicia sesión una sola vez antes de ejecutar los demás tests.

El flujo es:

```text
auth.setup.ts
      |
      v
Abrir pantalla de login
      |
      v
Iniciar sesión
      |
      v
Guardar estado de autenticación
      |
      v
storageState
      |
      +-------------------------------+
      |               |               |
      v               v               v
   spec A            spec B          spec C
```

Los specs posteriores reutilizan el estado de sesión almacenado en lugar de repetir el login en cada prueba.

Esto permite:

- reducir tiempo de ejecución;
- evitar duplicación de pasos de autenticación;
- mantener los tests enfocados en el flujo funcional que realmente quieren validar;
- evitar que un fallo de login repetido genere múltiples fallos secundarios.

`auth.setup.ts` depende de un usuario válido disponible en la base E2E. Ese usuario proviene de los datos cargados mediante el `seed`.

---

# Estrategia de datos dentro de los tests

La suite utiliza dos enfoques de datos.

## 1. Datos provenientes del `seed`

Algunos tests necesitan que ciertos registros ya existan antes de comenzar.

Estos casos utilizan los datos cargados automáticamente en `db-e2e`.

Los casos confirmados que dependen del `seed` son:

| Archivo / setup | Dependencia | Motivo |
|---|---|---|
| `auth.setup.ts` | Usuario del `seed` | Necesita credenciales válidas para generar la sesión compartida |
| `view-kanban-board.spec.ts` | Proyecto y datos de ejemplo del `seed` | Abre y valida un tablero previamente poblado |

La documentación previa del proyecto ya indicaba que la suite E2E necesitaba el `seed` original porque al menos una prueba utilizaba el proyecto de ejemplo.

---

## 2. Datos creados por cada prueba

Los tests que validan operaciones CRUD no deberían depender de que el `seed` contenga exactamente el recurso que necesitan modificar.

En estos casos, la propia prueba prepara sus datos durante la etapa de **arrange**, por ejemplo:

```text
Test
 |
 +-- Crear proyecto / tarea necesaria
 |
 +-- Ejecutar la acción a probar
 |
 `-- Verificar el resultado
```

Esto aplica a los specs cuyo flujo comienza creando explícitamente el recurso que utilizarán durante el escenario, como pruebas de:

- creación de proyectos;
- edición de proyectos creados para el caso;
- creación de Work Items;
- modificación o movimiento de Work Items creados para el caso;
- archivado/restauración cuando el propio test prepara previamente el elemento;
- otros flujos CRUD que generan nombres o registros propios.

Estos datos siguen almacenándose en `db-e2e`, pero existen únicamente durante el entorno de ese build y desaparecen cuando Jenkins elimina los contenedores y volúmenes.

---

# Resumen de dependencia de datos

| Tipo de prueba | Fuente principal de datos | ¿Depende del seed? |
|---|---|---|
| `auth.setup.ts` | Usuario existente | Sí |
| Visualización del tablero de ejemplo (`view-kanban-board.spec.ts`) | Proyecto y Work Items existentes | Sí |
| Tests que crean un proyecto durante el escenario | Datos creados por el propio test | No, salvo la sesión autenticada |
| Tests que crean Work Items durante el escenario | Datos creados por el propio test | No, salvo la sesión autenticada |
| Tests CRUD que preparan explícitamente su recurso | Datos creados durante el arrange | No, salvo la sesión autenticada |
| Specs que buscan por nombre/id un recurso ya incluido en `seed.sql` | `seed.sql` | Sí |

> La sesión autenticada compartida es una dependencia transversal: aunque un spec cree sus propios datos funcionales, normalmente reutiliza la sesión generada por `auth.setup.ts`, cuyo usuario sí proviene del `seed`.

---

# Diferencia entre integración y E2E

La estrategia de datos es diferente porque cada nivel de pruebas tiene un objetivo distinto.

| Característica | Integración | E2E |
|---|---|---|
| Base | `db-test` | `db-e2e` |
| Esquema | Sí | Sí |
| Seed | No | Sí |
| Datos preparados por tests | Sí | Sí, cuando corresponde |
| Navegador | No | Sí, Playwright |
| Sesión compartida | No aplica | Sí, mediante `auth.setup.ts` |
| Objetivo | API + repositorios + PostgreSQL | Flujo completo del usuario |

Las pruebas de integración buscan controlar completamente sus datos y por ello trabajan sobre una base con solo el esquema.

Las pruebas E2E, en cambio, necesitan representar un entorno funcional completo y por eso utilizan una base inicializada con esquema y `seed`.

---

# Ejecución reproducible

La estrategia busca que una ejecución no dependa de ejecuciones anteriores.

Los principios utilizados son:

1. **Aislamiento por tipo de prueba**  
   Integración y E2E utilizan bases distintas.

2. **Estado inicial conocido**  
   `db-e2e` comienza con esquema y `seed`.

3. **Datos propios cuando corresponde**  
   Los tests CRUD crean los recursos específicos que necesitan.

4. **Sesión compartida**  
   `auth.setup.ts` realiza el login una vez y los demás specs reutilizan el estado autenticado.

5. **Limpieza por build**  
   Jenkins elimina los contenedores y volúmenes al finalizar, evitando reutilizar datos residuales.

---

# Flujo general en Jenkins

```text
Build Jenkins
     |
     +----------------------------------+
     |                                  |
     v                                  v
Crear db-test                       Crear db-e2e
     |                                  |
     v                                  v
Cargar schema                    Cargar schema + seed
     |                                  |
     v                                  v
Tests integración                  auth.setup.ts
                                        |
                                        v
                                  Guardar sesión
                                        |
                                        v
                                   Specs E2E
                                        |
                         +--------------+--------------+
                         |                             |
                         v                             v
                   Datos del seed              Datos creados
                                                por el test
     |                                  |
     +----------------+-----------------+
                      |
                      v
             Finalizar build
                      |
                      v
       Eliminar contenedores y volúmenes
```

---

# Consideraciones

- Los tests E2E no deben ejecutarse contra la base de integración.
- Los tests de integración no deben depender del `seed` de E2E.
- Un spec debería depender del `seed` únicamente cuando el objetivo del escenario requiere explícitamente datos preexistentes.
- Para operaciones CRUD es preferible que el test cree los recursos que posteriormente modificará o eliminará.
- Los nombres o identificadores de recursos creados por los tests deben evitar colisiones entre escenarios.
- La autenticación compartida reduce duplicación, pero implica que el usuario utilizado por `auth.setup.ts` debe existir en el `seed`.
- La eliminación de los volúmenes al finalizar el build garantiza que los cambios realizados por un test no persistan hacia builds posteriores.

---

# Resumen

La estrategia de datos utilizada en las pruebas automatizadas puede resumirse como:

```text
Integración
db-test
schema
datos preparados por cada test

E2E
db-e2e
schema + seed
sesión compartida
datos del seed + datos creados por cada spec
```

Con esta estrategia se consigue un entorno aislado, repetible y adecuado para la ejecución automática de las pruebas E2E dentro de Jenkins.
