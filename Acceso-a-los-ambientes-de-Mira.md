El proyecto Mira dispone de dos ambientes independientes alojados en Amazon EC2 (AWS): producción e integración continua.

## 1. Ambiente de producción

Permite acceder a la aplicación web y revisar las funcionalidades implementadas durante las distintas entregas del proyecto.

| Parámetro | Información |
|---|---|
| URL | [mira-usm.duckdns.org](https://mira-usm.duckdns.org/) |
| Disponibilidad | Continua* |
| Infraestructura | Amazon EC2 |
| Propósito | Uso y evaluación de la aplicación |
| Actualizaciones | Automáticas mediante GitHub Actions |

Para acceder a las funcionalidades de Mira se requiere iniciar sesión con una cuenta de usuario de la aplicación.

* Puede apagarse en algunos minutos la maquina por inactividad o para ahorrar tokens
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