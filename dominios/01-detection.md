# Dominio 1 · Detection (16 %)

## Tarea 1.1 · Monitoreo y alertas para una cuenta u organización

| Habilidad | En español | Servicios clave |
|---|---|---|
| 1.1.1 | Analizar las cargas para definir qué monitorear | — |
| 1.1.2 | Estrategias de monitoreo de cargas (por ejemplo, health checks) | Route 53 health checks, CloudWatch |
| 1.1.3 | Agregar eventos de seguridad y monitoreo | Security Hub, Security Lake, EventBridge |
| 1.1.4 | Métricas, alertas y dashboards para detectar anomalías | GuardDuty, Security Lake, Security Hub, Macie |
| 1.1.5 | Automatizar evaluaciones e investigaciones periódicas | Conformance packs de Config, Security Hub, SSM State Manager |

## Tarea 1.2 · Soluciones de logging

| Habilidad | En español | Servicios clave |
|---|---|---|
| 1.2.1 | Elegir fuentes de ingesta y almacenamiento según los requisitos | — |
| 1.2.2 | Configurar logging (trail de organización, cuenta dedicada de logs, agente de CloudWatch) | CloudTrail, CloudWatch Logs |
| 1.2.3 | Almacenamiento de logs y data lakes, integración con terceros | **Security Lake** |
| 1.2.4 | Analizar logs | CloudWatch Logs Insights, Athena, hallazgos de Security Hub |
| 1.2.5 | Normalizar, parsear y correlacionar logs | OpenSearch, Lambda, Managed Grafana |
| 1.2.6 | Elegir fuentes de logs según el diseño de red y las amenazas | VPC Flow Logs, **Transit Gateway Flow Logs**, **Route 53 Resolver query logs** |

## Tarea 1.3 · Troubleshooting de monitoreo, logging y alertas

| Habilidad | En español | Ejemplos |
|---|---|---|
| 1.3.1 | Analizar funcionamiento, permisos y configuración | Logging de Lambda, API Gateway y CloudFront; health checks |
| 1.3.2 | Corregir configuraciones erróneas | Agente de CloudWatch mal configurado, logs que no llegan |

## ✅ Qué saber

**Detección: qué hace cada servicio**

| Servicio | Qué hace | Qué NO hace |
|---|---|---|
| **GuardDuty** | Detecta amenazas analizando CloudTrail, VPC Flow Logs, DNS y más. Tiene protecciones adicionales: S3, EKS, Runtime Monitoring (EC2/ECS/EKS), Malware Protection (EC2 y S3), RDS, Lambda | No bloquea nada; no es un registro de auditoría |
| **Security Hub** | Centraliza hallazgos y evalúa controles (CIS, AWS FSBP, PCI); permite custom actions | No detecta amenazas por sí mismo |
| **Security Lake** | Data lake de seguridad en S3, normalizado en **OCSF**, con suscriptores de terceros | No es un SIEM ni genera alertas |
| **Macie** | Descubre datos sensibles en S3 (PII, credenciales). *Automated discovery* = muestreo continuo | No mira tráfico ni otros servicios fuera de S3 |
| **Inspector** | Vulnerabilidades (CVE) en EC2, imágenes de ECR y Lambda; alcanzabilidad de red; SBOM | No detecta ataques en curso |
| **Detective** | Investigación y causa raíz con grafos de comportamiento | No bloquea ni remedia |
| **Config** | Estado de configuración, historial y cumplimiento (rules); consolida cambios rápidos | No registra quién leyó datos |
| **CloudTrail** | Quién hizo qué en la API. Management events por defecto; **data events** (S3, Lambda, DynamoDB) hay que activarlos | No ve tráfico web ni el contenido de las peticiones |

**Datos clave de logging**

- **CloudTrail:**
  - Un **trail de organización** se crea desde la management account (o el admin delegado) y cubre las cuentas actuales y futuras.
  - Desde la **consola** el trail es multirregión por defecto; desde la **CLI/API** es de una sola región. Se corrige con `update-trail --is-multi-region-trail`.
  - La primera copia de los management events es gratuita; un segundo trail duplica costos.
  - **CloudTrail Lake** guarda eventos en *event data stores* consultables con SQL, sin Athena.
- **GuardDuty y DNS:** solo analiza DNS que pasa por el **Route 53 Resolver** de la VPC. Si la VPC usa un resolver propio por DHCP options, no hay hallazgos DNS.
- **EC2** no envía memoria ni disco a CloudWatch: hace falta el **CloudWatch agent**.
- **Instancias efímeras (Auto Scaling):** los logs deben salir en tiempo real con el agente de CloudWatch. Copiar periódicamente provoca pérdidas.
- **Destinos nativos de logs:**
  - ALB / NLB access logs → **solo S3**.
  - WAF → CloudWatch Logs, S3 o Firehose (**nunca CloudTrail**).
  - API Gateway access logs → CloudWatch Logs (o Firehose).
  - VPC Flow Logs → CloudWatch Logs, S3 o Firehose.
- **Analizar:** Logs Insights (logs en CloudWatch) · Athena (logs en S3; *partition projection* = más rápido y barato) · OpenSearch (búsqueda y dashboards) · QuickSight (visualización sobre Athena).
- **Alertas:** metric filter → alarma de CloudWatch (admite **anomaly detection** como umbral) → SNS. Los eventos de la API se capturan con EventBridge sobre CloudTrail.
- **Shield Advanced** publica métricas de CloudWatch (`DDoSDetected`), sobre las que se crean alarmas.

## 🧪 Escenarios de práctica

| Escenario | Solución | Por qué | Trampa |
|---|---|---|---|
| Hallazgo DNS de prueba de GuardDuty nunca aparece | La VPC usa un resolver DNS propio (DHCP options) | GuardDuty solo ve Route 53 Resolver | Culpar a Flow Logs o a la agregación entre regiones |
| Alertar cuando ocurra un DDoS | Alarma de CloudWatch sobre métricas de Shield Advanced | Es el único servicio que detecta DDoS | Macie, Inspector o Firewall Manager |
| Registrar solo la configuración **final** tras varios cambios rápidos | AWS Config | Registra estado y consolida cambios | CloudTrail o CloudWatch (eventos, no estado) |
| El trail creado por CLI no registra regiones nuevas | Convertir **el mismo** trail en multirregión | Un cambio, sin duplicados | Crear un segundo trail |
| Al menos un trail en todas las cuentas, incluidas las futuras | Trail de organización | Cobertura automática | Lambda por cuenta; SCP (solo evita borrar) |
| Reactivar CloudTrail si alguien lo apaga | Regla de Config + remediación `AWS-EnableCloudTrail` | Remediación nativa | EventBridge escuchando `StartLogging` (evento equivocado) |
| Saber quién leyó objetos S3, con formato estructurado y casi en tiempo real | CloudTrail **data events** | No vienen activados | Server access logs (tardíos, texto plano) |
| Patrones de acceso de API Gateway sin parsear logs | Access logging + CloudWatch Logs Insights | Logs Insights interpreta los campos | CloudTrail (plano de control) |
| Visualizar bots en los logs del ALB | S3 → Athena → QuickSight | El ALB solo escribe en S3 | "Enviar logs del ALB a CloudWatch/OpenSearch" |
| Analizar ataques de capa 7 en logs de WAF | WAF → S3 → Athena con partition projection | Destino nativo y consulta SQL barata | WAF → CloudTrail |
| Anomalías en logs de EKS casi en tiempo real | CloudWatch Logs + metric filter + alarma con anomaly detection + SNS | Nativo | Detective o Athena |
| Centralizar Flow Logs y CloudTrail para consultas forenses | S3 + Athena | Destino común y SQL | Metric/subscription filters como "consulta" |
| Logs perdidos tras un scale-in, retención de 1 año | Agente de CloudWatch → CloudWatch Logs | Salida inmediata | Copia diaria a EFS |
| Avisar **antes** de que se elimine una clave KMS | EventBridge para `ScheduleKeyDeletion`/`DisableKey` → SNS | La eliminación espera 7–30 días | `DeleteAlias` |
| Encontrar datos sensibles en S3 y avisar por SNS | Macie + EventBridge → SNS | Macie publica en EventBridge | Config o GuardDuty |
| Muchos buckets: hallar los sensibles y luego escanearlos a fondo | Macie automated discovery + jobs dirigidos | Muestreo continuo + escaneo enfocado | Lambda por objeto (no cubre lo existente) |
| Inventario de datos sensibles de toda la organización en un solo lugar | Admin delegado de Macie y Security Hub | Hallazgos centralizados | Inspector o Trusted Advisor |
| Investigar un rol con informe de comportamiento anómalo | Amazon Detective | Investigación y grafos | Audit Manager o Inspector |
| RDS nunca público, aviso casi en tiempo real | Regla `rds-instance-public-access-check` + EventBridge (cambio de compliance) + SNS | Patrón Config → EventBridge → SNS | Event notifications de RDS |


---

[⬅️ Volver al índice](../README.md)
