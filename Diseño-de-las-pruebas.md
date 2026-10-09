## Arquitectura y diseño de pruebas de software
### Enfoque Seleccionado

Para el proyecto Mira se decidió implementar una estrategia de pruebas automatizadas por niveles, con el objetivo de verificar tanto el funcionamiento individual de los componentes como la integración entre las distintas partes de la aplicación.

Se seleccionaron tres herramientas principales:

- Vitest + React Testing Library: pruebas de componentes del frontend.

- Jest + Supertest: pruebas unitarias e integración del backend.

- Playwright: pruebas End-to-End (E2E) del sistema completo.

La estrategia general sigue el siguiente esquema:
```
                GitHub Actions
                      |
             Verificaciones de CI
                      |
         +------------+------------+
         |            |            |
     Componentes  Integración     E2E
         |            |            |
       Vitest       Jest       Playwright
     React Testing  Supertest      |
       Library        |         Navegador
         |         Express          |
      Componentes      |        Frontend
       de React    PostgreSQL       |
         |         de pruebas       API
      API simulada                   |
                                PostgreSQL
```
Cada nivel permite detectar diferentes tipos de errores y aporta una cobertura complementaria.

Este enfoque busca identificar los problemas lo antes posible, reducir la necesidad de pruebas manuales repetitivas y facilitar la incorporación de nuevas funcionalidades.

## Niveles de las pruebas
### Pruebas unitarias
Las pruebas unitarias tienen como objetivo comprobar el comportamiento de funciones o unidades de código de forma aislada.

Permiten validar aspectos como:
- Funciones de validación.
- Transformaciones de datos.
- Reglas de negocio.
- Manejo de condiciones y errores.
- Resultados esperados para distintas entradas.

Para el backend se seleccionó **Jest** como framework de pruebas.

La estructura considera:
```
apps/api/tests/
└── unit/
```

**Estado actual:** la estructura para pruebas unitarias del backend está preparada, pero todavía no se han incorporado casos específicos en esta carpeta.

Esto permite agregar nuevas pruebas a medida que se implementen reglas de negocio independientes.

### Pruebas de componentes del frontend
Para el frontend se decidió utilizar **Vitest** junto con **React Testing Library**.

Estas pruebas verifican el comportamiento de los componentes desde la perspectiva del usuario, sin necesidad de levantar el backend ni una base de datos.

Su funcionamiento general es:
```
Vitest
   |
React Testing Library
   |
Componente React
   |
Interacciones simuladas
   |
API simulada (mock)
   |
Validación del resultado
```

Se busca comprobar que los componentes:

* Rendericen correctamente sus elementos.

* Permitan ingresar información.

* Respondan a las interacciones.

* Ejecuten las operaciones esperadas.

* Informen adecuadamente los errores.

* Realicen la navegación correspondiente.

**Pruebas implementadas**: 
- 

Estas pruebas se ejecutan mediante GitHub Actions antes aceptar pull request.

###Pruebas de integración del backend

Las pruebas de integración verifican el funcionamiento conjunto de distintos módulos del backend y su interacción con PostgreSQL.

Para este propósito se seleccionaron Jest y Supertest.

A diferencia de las pruebas unitarias, estas utilizan una base de datos real, pero separada del entorno de desarrollo.

El flujo general es:
```
Jest
  |
Supertest
  |
Express (app.ts)
  |
Routes
  |
Controllers
  |
Repositories
  |
PostgreSQL de pruebas
```

Una ventaja importante es que **Supertest permite importar directamente app.ts**, por lo que no es necesario iniciar el servidor HTTP mediante server.ts.

Esto permite ejecutar las solicitudes y comprobar las respuestas de la API dentro del entorno de pruebas.