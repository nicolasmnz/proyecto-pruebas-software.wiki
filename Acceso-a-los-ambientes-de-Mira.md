El proyecto Mira dispone de dos ambientes independientes alojados en Amazon EC2 (AWS): producción e integración continua.

## 1. Ambiente de producción

El ambiente de producción permite acceder a la aplicación web Mira y
evaluar las funcionalidades implementadas durante las distintas entregas
del proyecto.

| Parámetro | Información |
|---|---|
| URL | [mira-usm.duckdns.org](https://mira-usm.duckdns.org/) |
| Disponibilidad | Continua, sujeta a disponibilidad de recursos |
| Infraestructura | Amazon EC2 |
| Propósito | Uso y evaluación de la aplicación |
| Actualizaciones | Automáticas mediante GitHub Actions |

La instancia no cuenta con un horario fijo de funcionamiento. Sin embargo,
podrá detenerse temporalmente durante períodos de inactividad o para
optimizar el consumo de los créditos disponibles en AWS.

En caso de que la plataforma no se encuentre disponible, se puede
solicitar su reactivación a los integrantes del equipo.

### 1.1. Usuarios de prueba

Para facilitar la evaluación de las funcionalidades de Mira, se dispone
de un conjunto de cuentas de prueba incorporadas mediante el `seed` de
la base de datos.

| Correo | Estado |
|---|---|
| `ana@pruebas.cl` | Activo |
| `carlos@pruebas.cl` | Activo |
| `maria@pruebas.cl` | Activo |
| `diego@pruebas.cl` | Activo |
| `sofia@pruebas.cl` | Desactivado |

## 2. Ambiente de integración continua

Permite consultar las ejecuciones automatizadas de Jenkins, los resultados de las pruebas y los artefactos generados.

| Parámetro | Información |
|---|---|
| URL | [mira-jenkins.duckdns.org](https://mira-jenkins.duckdns.org/) |
| Infraestructura | Amazon EC2 |
| Inicio del período de disponibilidad | 24 de noviembre de 2026 |
| Término del período de disponibilidad | 19 de diciembre de 2026 a las 03:30 |
| Horario diario de encendido | 18:30 |
| Horario diario de apagado | 03:30 del día siguiente |
| Zona horaria | Chile continental (`America/Santiago`) |

El horario de funcionamiento se encuentra automatizado mediante AWS EventBridge Scheduler, con el propósito de optimizar el consumo de los créditos disponibles en AWS.

### 2.1. Perfiles de acceso

| Perfil | Usuario | Permisos |
|---|---|---|
| Administrador | `admin` | Administración de Jenkins |
| Profesor | `profesor` | Solo lectura |
| Ayudante | `ayudante` | Solo lectura |

Las cuentas destinadas a la revisión académica permiten:

- Consultar los pipelines y su historial de ejecuciones.
- Revisar los resultados de las pruebas automatizadas.
- Consultar los registros de ejecución (Console Output).
- Consultar y descargar los reportes y artefactos disponibles.

Las credenciales se proporcionan individualmente de forma privada y no se publican en el repositorio ni en la Wiki.

### 2.2. Acceso fuera del horario establecido

En caso de requerir acceso fuera del horario indicado, una extensión del período de disponibilidad o presentar inconvenientes con las credenciales, se deberá contactar al integrante responsable de Testing y Ambiente.

## 3. Documentación relacionada

- [[Arquitectura general CI-CD]]
- [[Infraestructura de integración continua — Jenkins en AWS]]
- [[Despliegue continuo con GitHub Actions]]
- [[Estrategia de pruebas]]