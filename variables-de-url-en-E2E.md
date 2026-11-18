# Variables de entorno para pruebas E2E

Las pruebas End-to-End utilizan dos direcciones diferentes:

- una URL para acceder al **frontend**;
- una URL para realizar solicitudes a la **API**.

Esto permite ejecutar ambos servicios en puertos o entornos diferentes sin modificar los tests.

---

## URL del frontend

Playwright resuelve la URL base del frontend utilizando el siguiente orden de prioridad:

```text
BASE_URL
   ↓ si no existe
E2E_BASE_URL
   ↓ si no existe
http://localhost:5173
```

| Variable | Uso | Valor por defecto | Prioridad |
|---|---|---|---:|
| `BASE_URL` | URL principal del frontend utilizada por Playwright | — | 1 |
| `E2E_BASE_URL` | URL alternativa del frontend, mantenida por compatibilidad con CI | — | 2 |
| Sin variable | Entorno local por defecto | `http://localhost:5173` | 3 |

Si se definen ambas variables, `BASE_URL` tiene prioridad.

---

## URL de la API

Las pruebas E2E que necesitan acceder directamente al backend utilizan:

```text
E2E_API_URL
```

Su resolución es:

```text
E2E_API_URL
   ↓ si no existe
http://localhost:3000
```

| Variable | Uso | Valor por defecto |
|---|---|---|
| `E2E_API_URL` | URL base de la API utilizada por las pruebas E2E | `http://localhost:3000` |

---

## Ejecución local

Sin variables definidas:

```text
Frontend: http://localhost:5173
API:      http://localhost:3000
```

También es posible definirlas manualmente.

### PowerShell

```powershell
$env:BASE_URL="http://localhost:5173"
$env:E2E_API_URL="http://localhost:3000"
npm run test:e2e
```

### Bash

```bash
BASE_URL=http://localhost:5173 \
E2E_API_URL=http://localhost:3000 \
npm run test:e2e
```

---

## Jenkins

Jenkins mantiene las variables específicas de E2E para conservar compatibilidad con el pipeline existente.

- `E2E_BASE_URL`: URL del frontend utilizado durante la ejecución E2E.
- `E2E_API_URL`: URL de la API utilizada durante la ejecución E2E.
- El puerto de la API puede ser calculado dinámicamente por el `Jenkinsfile`.

```text
Jenkins
   |
   |-- E2E_BASE_URL -> Frontend
   |
   `-- E2E_API_URL  -> API con puerto calculado por Jenkins
```

`BASE_URL` tiene mayor prioridad si se define explícitamente, pero Jenkins puede continuar utilizando `E2E_BASE_URL`.

> **Nota:** Los valores exactos asignados por Jenkins deben corresponder a los definidos actualmente en el `Jenkinsfile`.

---

## GitHub Actions

GitHub Actions utiliza las variables configuradas en el workflow E2E.

Para el frontend:

```text
BASE_URL > E2E_BASE_URL > http://localhost:5173
```

Para la API:

```text
E2E_API_URL > http://localhost:3000
```

Si el workflow no define explícitamente una variable, se utiliza el valor por defecto correspondiente.

> **Nota:** Los valores exactos utilizados por GitHub Actions deben corresponder a los definidos actualmente en `.github/workflows/`.

---

## Resumen

| Entorno | Frontend | API |
|---|---|---|
| Local sin variables | `http://localhost:5173` | `http://localhost:3000` |
| Local personalizado | `BASE_URL` | `E2E_API_URL` |
| Jenkins | `E2E_BASE_URL` o `BASE_URL` | `E2E_API_URL` |
| GitHub Actions | `BASE_URL` / `E2E_BASE_URL` según workflow | `E2E_API_URL` según workflow |

---

## Consideraciones

- `BASE_URL` corresponde a la variable recomendada para configurar la URL del frontend.
- `E2E_BASE_URL` se mantiene para compatibilidad con Jenkins y GitHub Actions.
- `E2E_API_URL` se utiliza exclusivamente para acceder directamente a la API desde las pruebas E2E.
- La URL del frontend y la URL de la API pueden utilizar puertos diferentes.
- Jenkins puede calcular dinámicamente el puerto de la API, por lo que los tests no deben asumir que siempre se ejecuta en el puerto `3000`.
- Si no se define ninguna variable, el entorno local continúa funcionando con los valores por defecto.
