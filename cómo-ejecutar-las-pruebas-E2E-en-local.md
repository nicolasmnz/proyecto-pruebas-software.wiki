# Cómo ejecutar local las pruebas E2E

Esta sección describe cómo levantar el entorno local del proyecto con los datos de ejemplo y ejecutar la suite completa de pruebas End-to-End con Playwright.

---

## Prerrequisitos

Antes de ejecutar las pruebas E2E, el equipo debe tener instalado:

- **Node.js 24**
- **Docker**
- **Docker Compose**
- **Chromium para Playwright**

El proyecto utiliza Node 24, por lo que se recomienda verificar la versión con:

```bash
node --version
```

La versión esperada debe corresponder a Node 24.

También es necesario verificar que Docker y Docker Compose estén disponibles:

```bash
docker --version
docker compose version
```

---

## 1. Clonar el repositorio

Desde una terminal:

```bash
git clone https://github.com/nicolasmnz/proyecto-pruebas-software.git
cd proyecto-pruebas-software
```

---

## 2. Crear el archivo de variables de entorno

El proyecto utiliza un único archivo `.env` en la raíz.

Si es un clon limpio, copiar el archivo de ejemplo:

```bash
cp .env.example .env
```

En PowerShell:

```powershell
Copy-Item .env.example .env
```

---

## 3. Instalar dependencias

Ejecutar:

```bash
npm install
```

Esto instala las dependencias del frontend, backend y pruebas del monorepo.

---

## 4. Instalar Chromium para Playwright

La primera vez que se ejecutan las pruebas E2E en un equipo es necesario instalar Chromium:

```bash
npx playwright install chromium
```

---

## 5. Levantar PostgreSQL con esquema y seed

Las pruebas E2E necesitan una base de datos inicializada con el esquema y los datos del `seed`.

Para levantar la base:

```bash
npm run db:up
```

Si se quiere garantizar que la base parte desde un estado limpio y que el `seed` se cargue nuevamente, ejecutar:

```bash
npm run db:reset
```

Esto recrea la base de desarrollo y vuelve a cargar:

- el esquema;
- los usuarios de prueba;
- los proyectos de ejemplo;
- los Work Items y demás datos definidos en `seed.sql`.

> Para una ejecución E2E reproducible se recomienda utilizar `npm run db:reset` antes de correr la suite completa.

---

## 6. Levantar la API

En una terminal nueva:

```bash
npm run dev:api
```

La API queda disponible por defecto en:

```text
http://localhost:3000
```

Se puede comprobar que está funcionando visitando:

```text
http://localhost:3000/api/health
```

---

## 7. Levantar el frontend

En otra terminal:

```bash
npm run dev:web
```

El frontend queda disponible por defecto en:

```text
http://localhost:5173
```

---

## 8. Ejecutar la suite E2E

Con la base de datos, API y frontend levantados, abrir una tercera terminal y ejecutar:

```bash
npm run test:e2e
```

Por defecto:

- Playwright utiliza el frontend en `http://localhost:5173`;
- los tests que acceden directamente a la API utilizan `http://localhost:3000`, salvo que se definan variables de entorno distintas.

La configuración del frontend respeta el siguiente orden:

```text
BASE_URL
   >
E2E_BASE_URL
   >
http://localhost:5173
```

Y para la API:

```text
E2E_API_URL
   >
http://localhost:3000
```

---

# Resumen de ejecución

En un clon limpio, la secuencia completa es:

```bash
git clone https://github.com/nicolasmnz/proyecto-pruebas-software.git
cd proyecto-pruebas-software

cp .env.example .env

npm install

npx playwright install chromium

npm run db:reset
```

Luego, en terminales separadas:

### Terminal 1

```bash
npm run dev:api
```

### Terminal 2

```bash
npm run dev:web
```

### Terminal 3

```bash
npm run test:e2e
```

---

# Ejecutar Playwright mostrando el navegador

Por defecto, las pruebas E2E se ejecutan en modo headless.

Para ver el navegador durante la ejecución se puede utilizar `--headed`.

Por ejemplo, para ejecutar toda la suite mostrando Chromium:

```bash
npx playwright test --headed
```

También es posible ejecutar un spec específico:

```bash
npx playwright test tests/e2e/view-kanban-board.spec.ts --headed
```

Esto es útil para:

- observar el flujo de usuario;
- depurar selectores;
- revisar navegación;
- verificar visualmente un caso que está fallando.

---

# Ver el informe de la última ejecución

Playwright genera un informe HTML con los resultados de la ejecución.

Para abrir el último reporte:

```bash
npx playwright show-report
```

El reporte permite revisar:

- tests aprobados;
- tests fallidos;
- duración;
- errores;
- traces y evidencias disponibles;
- información del navegador utilizado.

---

# Verificación desde un clon limpio

Como criterio de validación de esta guía, otro integrante del equipo debe seguir estos pasos desde un clon limpio del repositorio.

La validación consiste en comprobar que pueda:

1. clonar el repositorio;
2. crear el `.env`;
3. instalar las dependencias;
4. instalar Chromium;
5. recrear la base con esquema y seed;
6. levantar API y frontend;
7. ejecutar:

```bash
npm run test:e2e
```

8. ejecutar al menos una prueba en modo visible con:

```bash
npx playwright test --headed
```

9. abrir el reporte con:

```bash
npx playwright show-report
```

Si el flujo completo funciona sin pasos adicionales no documentados, la guía se considera reproducible.

---

# Consideraciones

- La base debe contener el `seed` esperado por los tests E2E.
- Si los datos fueron modificados durante pruebas manuales, ejecutar nuevamente:

```bash
npm run db:reset
```

- Si Playwright indica que Chromium no está instalado:

```bash
npx playwright install chromium
```

- Si el frontend no responde, verificar que `npm run dev:web` siga ejecutándose.
- Si la API no responde, verificar:

```text
http://localhost:3000/api/health
```

- Si se desea probar contra otra URL, utilizar `BASE_URL`, `E2E_BASE_URL` o `E2E_API_URL` según corresponda.

---

# Checklist

- [ ] Node.js 24 instalado
- [ ] Docker instalado
- [ ] Docker Compose disponible
- [ ] Dependencias instaladas con `npm install`
- [ ] Chromium instalado con `npx playwright install chromium`
- [ ] `.env` creado
- [ ] Base recreada con esquema y seed
- [ ] API levantada
- [ ] Frontend levantado
- [ ] `npm run test:e2e` ejecutado correctamente
- [ ] Ejecución `--headed` verificada
- [ ] Reporte abierto con `npx playwright show-report`
- [ ] Otro integrante validó los pasos desde un clon limpio
