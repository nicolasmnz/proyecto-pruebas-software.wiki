## 1. Objetivo

Se implementó un mecanismo de despliegue continuo (CD) mediante GitHub Actions, permitiendo actualizar automáticamente la aplicación Mira alojada en AWS EC2 cuando se incorporan cambios a la rama `main`.

El objetivo es reducir la intervención manual, mantener actualizado el ambiente de producción y establecer un procedimiento de despliegue reproducible.

## 2. Arquitectura de despliegue continuo

El despliegue continuo se implementa mediante GitHub Actions y una instancia AWS EC2 dedicada al ambiente de producción.

El workflow `deploy.yml` se activa automáticamente ante cambios en la rama `main`, estableciendo una conexión SSH con el servidor para actualizar el código fuente, reconstruir los contenedores y realizar la limpieza de recursos Docker.

```mermaid
flowchart TD
    GH[Repositorio GitHub]
    MAIN[Rama main]

    GH --> MAIN

    MAIN -->|Evento push| CD[GitHub Actions CD - deploy.yml]

    SECRETS[GitHub Actions Secrets]
    SECRETS -->|Credenciales SSH| CD

    CD --> RUNNER[Runner Ubuntu]
    RUNNER --> SSH[appleboy/ssh-action]

    subgraph PROD[EC2 - Producción]
        REPO[Repositorio local]
        PULL[git pull origin main]
        BUILD[docker compose up -d --build]
        CLEAN[Limpieza de imágenes y caché]

        REPO --> PULL
        PULL --> BUILD
        BUILD --> CLEAN

        subgraph APP[Aplicación Mira]
            WEB[Frontend]
            API[Backend]
            DB[(PostgreSQL)]

            WEB --> API
            API --> DB
        end

        BUILD -->|Actualización de servicios| APP
    end

    SSH -->|Conexión SSH| REPO
    GH -->|Código fuente| PULL
    RUNNER -->|Resultado del workflow| GH

    USER[Usuarios de Mira] --> WEB
```

Las credenciales de conexión se almacenan mediante GitHub Actions Secrets. El ambiente de producción permanece independiente de Jenkins, permitiendo realizar despliegues incluso cuando el servidor de integración continua se encuentra apagado.

## 3. Coexistencia de Jenkins y GitHub Actions

| Responsabilidad | Jenkins | GitHub Actions |
|---|---|---|
| Integración continua | Sí | Sí |
| Validación de Pull Requests | Sí | Sí |
| Pruebas automatizadas | Sí | Sí |
| Publicación de resultados en GitHub | Sí | Sí |
| Administración de agentes propios | Sí | No aplica |
| Notificaciones dedicadas a Slack | Sí | Sí|
| Despliegue en producción | No | Sí |
| Independencia de EC2 Jenkins | No | Sí |

Se decidió conservar ambas herramientas por las siguientes razones:

- Mantener el mecanismo de despliegue previamente implementado.
- Incorporar experiencia en la administración de servidores y agentes de integración continua.
- Mantener disponibles las validaciones de GitHub Actions cuando Jenkins se encuentra apagado.
- Evitar que Jenkins requiera credenciales de acceso al ambiente de producción.
- Separar las responsabilidades de validación y despliegue.

## 4. Workflow de despliegue

El despliegue se encuentra definido en el archivo `.github/workflows/deploy.yml`.

```yaml
name: Despliegue automático en EC2

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Conectar a EC2 y actualizar contenedores
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            cd /home/ubuntu/proyecto-pruebas-software
            git pull origin main
            docker compose up -d --build
            docker image prune -f
            docker builder prune -f
```

### 4.1. Evento de activación

El workflow se activa automáticamente cuando se realiza un `push` a la rama `main`, incluyendo los cambios incorporados mediante el merge de un Pull Request.

Se restringió el despliegue a esta rama para evitar que cambios en desarrollo lleguen directamente al ambiente de producción.

### 4.2. Proceso de despliegue

| Etapa | Descripción |
|---|---|
| Activación | GitHub detecta cambios en `main`. |
| Runner | GitHub Actions provisiona un entorno Ubuntu. |
| Conexión SSH | Se establece una conexión con la instancia EC2 de producción. |
| Actualización | Se obtiene el código actualizado desde `main`. |
| Construcción | Docker Compose construye las imágenes correspondientes. |
| Despliegue | Se actualizan los contenedores de la aplicación. |
| Limpieza | Se eliminan imágenes colgantes y caché de construcción no utilizada. |

La actualización se realiza sobre la infraestructura existente, evitando reinstalar las dependencias del servidor o recrear manualmente el ambiente de producción.

## 5. Integración con Slack 

### 5.1. Integración con GitHub Actions

Se utilizó la aplicación oficial de GitHub para Slack, configurando una suscripción a los workflows asociados a eventos `push` y `pull_request`.

Las notificaciones se publican en el canal `#github-actions`, permitiendo realizar el seguimiento de las validaciones automatizadas y los despliegues de producción.

<img width="1847" height="840" alt="image" src="https://github.com/user-attachments/assets/580bde51-04fb-44d9-b593-5aa4d2a4864e" />


### 5.2. Integración con el repositorio GitHub

Se configuró el canal `#github` mediante suscripciones a los siguientes eventos:

- Commits publicados en cualquier rama.
- Creación y eliminación de ramas.
- Actividad de Pull Requests.

<img width="1831" height="821" alt="image" src="https://github.com/user-attachments/assets/7c379aa1-8de9-46a0-9b28-67b71f52eb1a" />

## 6. Seguridad y gestión de credenciales

La conexión SSH se realiza mediante la acción `appleboy/ssh-action`, utilizando credenciales almacenadas en GitHub Actions Secrets.

| Secret | Propósito |
|---|---|
| `EC2_HOST` | Dirección de la instancia de producción. |
| `EC2_USER` | Usuario autorizado para establecer la conexión SSH. |
| `EC2_SSH_KEY` | Clave privada utilizada para la autenticación. |

Las credenciales no se almacenan directamente en el repositorio ni en el workflow.

Asimismo, Jenkins no utiliza estas credenciales, manteniendo separados los accesos a los ambientes de integración continua y producción.

## 7. Decisiones técnicas

| Decisión | Justificación |
|---|---|
| GitHub Actions | Conservar el mecanismo existente de despliegue automatizado. |
| AWS EC2 | Disponer de un ambiente de producción independiente. |
| Conexión SSH | Ejecutar las operaciones directamente sobre el servidor. |
| Docker Compose | Administrar la aplicación y sus dependencias de manera centralizada. |
| Despliegue desde `main` | Evitar publicar cambios pertenecientes a ramas de desarrollo. |
| GitHub Secrets | Mantener las credenciales fuera del código fuente. |
| Limpieza de imágenes y caché | Controlar el crecimiento del almacenamiento utilizado por Docker. |
| Separación de instancias | Evitar que las pruebas de Jenkins interfieran con producción. |

> Para más información sobre la infraestructura de pruebas, consultar [Infraestructura de integración continua — Jenkins en AWS](https://github.com/nicolasmnz/proyecto-pruebas-software/wiki/Infraestructura-de-integraci%C3%B3n-continua-%E2%80%94-Jenkins-en-AWS/).

## 8. Limitaciones y mejoras futuras

La implementación actual permite automatizar el despliegue, aunque existen oportunidades de mejora:

- Condicionar explícitamente el despliegue al éxito de las validaciones de CI.
- Verificar el estado de los servicios después de actualizar los contenedores.
- Incorporar un mecanismo de rollback ante despliegues fallidos.
- Evitar ejecuciones simultáneas del workflow de despliegue.
- Incorporar notificaciones específicas sobre el resultado del despliegue.

Estas mejoras permitirían aumentar la confiabilidad y trazabilidad del proceso.
