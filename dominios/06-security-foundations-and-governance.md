# Dominio 6 · Security Foundations and Governance (14 %)

## Tarea 6.1 · Desplegar y gestionar cuentas de forma central

| Habilidad | En español | Ejemplos |
|---|---|---|
| 6.1.1 | Configurar AWS Organizations | OUs, cuentas, políticas |
| 6.1.2 | **Control Tower** en entornos nuevos y existentes | Controles opcionales y personalizados |
| 6.1.3 | Políticas de la organización | **SCP**, **RCP**, **AI services opt-out**, **declarative policies** |
| 6.1.4 | Gestionar servicios de seguridad de forma central | Cuentas de **administrador delegado** |
| 6.1.5 | Credenciales del usuario root | **Acceso root centralizado** para cuentas miembro, MFA, procedimientos *break-glass* |

## Tarea 6.2 · Despliegue seguro y consistente

| Habilidad | En español | Ejemplos |
|---|---|---|
| 6.2.1 | IaC entre cuentas | **StackSets**, IaC de terceros, **CloudFormation Guard**, **cfn-lint** |
| 6.2.2 | Etiquetas para organizar recursos | Por departamento, centro de costos o entorno |
| 6.2.3 | Políticas desde una fuente central | **Firewall Manager** |
| 6.2.4 | Compartir recursos entre cuentas | **Service Catalog**, **RAM** |

## Tarea 6.3 · Evaluar el cumplimiento

| Habilidad | En español | Ejemplos |
|---|---|---|
| 6.3.1 | Detectar, remediar y notificar incumplimientos | AWS Config (aggregator + remediación), Security Hub |
| 6.3.2 | Reunir evidencia de auditoría | **Audit Manager**, **Artifact** |
| 6.3.3 | Evaluar la arquitectura frente a buenas prácticas | **Well-Architected Tool** |

## ✅ Qué saber

**Políticas de AWS Organizations**

| Política | Qué controla | Ejemplo |
|---|---|---|
| **SCP** | Permisos **máximos** de los principales de **tus** cuentas (incluido el root de las cuentas miembro, pero **no** la management account) | Denegar `s3:DeleteBucket` en toda la org; denegar regiones |
| **RCP** | Permisos **máximos sobre tus recursos**, para **cualquier** principal (incluso externo) | Perímetro de datos: solo identidades de mi org acceden a mis buckets |
| **Declarative policies** | Configuración base de servicios (EC2, VPC, EBS) que persiste aunque salgan APIs nuevas | Bloquear acceso público a AMIs y snapshots, exigir IMDSv2 |
| **Tag policies** | Estandarizar claves y valores de etiquetas | `CostCenter` con valores permitidos |
| **AI services opt-out** | Que AWS no use tu contenido para mejorar servicios de IA | Opt-out a nivel de organización |
| **Backup policies** | Planes de AWS Backup centralizados | — |

- Las **SCP no pueden leer el contenido** de una petición (por ejemplo, el puerto o el CIDR de una regla de SG). Solo evalúan acciones, recursos y *condition keys* disponibles.
- **Tag policies:**
  - Por defecto **solo reportan**.
  - Con `enforced_for` **bloquean valores no permitidos**, pero **no obligan a que la etiqueta exista**. Para eso: **SCP con condición `Null`** sobre `aws:RequestTag/<clave>`.
  - Con `report_required_tag_for` validan despliegues de IaC.

**Control Tower: tipos de control**

| Tipo | Implementación | Momento |
|---|---|---|
| Preventivo | SCP / RCP | Impide la acción |
| Detectivo | Reglas de AWS Config | Detecta después |
| **Proactivo** | **CloudFormation Hooks** | Bloquea el despliegue **antes** de crear el recurso |

Hay controles obligatorios, fuertemente recomendados y opcionales (*elective*). Account Factory crea cuentas con la línea base aplicada.

**Administradores delegados**

- Usa una **cuenta de seguridad** como admin delegado de GuardDuty, Security Hub, Macie, Config, Inspector, Detective, Firewall Manager, etc. Minimiza el uso de la management account.
- Fíjate **de qué servicio** es admin delegado cada cuenta. Por ejemplo, ser admin delegado de Config **no** permite usar StackSets a nivel de organización.

**🆕 Root centralizado (6.1.5)**

- La management account (o un admin delegado) puede **eliminar las credenciales root** de las cuentas miembro y realizar tareas privilegiadas puntuales con `sts:AssumeRoot`, por ejemplo desbloquear una bucket policy que deniega a todos.
- *Break-glass:* acceso de emergencia documentado, con MFA y monitoreado.

**AWS Config: para qué sirve cada pieza**

| Necesidad | Pieza |
|---|---|
| Colección de reglas desplegable en la organización | **Conformance pack** |
| Centralizar datos de varias cuentas y regiones | **Aggregator** |
| Evaluar configuración real vs deseada | **Config rules** |
| Corregir automáticamente | Config + **SSM Automation** |
| Notificar cambios o violaciones | Config + **EventBridge / User Notifications** |

- **Organization conformance packs:** desde la management account **o el admin delegado de Config**. Se aplican a cuentas nuevas.
- Para **activar Config** en cuentas nuevas: **StackSets service-managed** con despliegue automático (desde la management account o el admin delegado de StackSets).

**Despliegue seguro**

- **CloudFormation Guard:** reglas *policy-as-code* que validan plantillas **en el pipeline**, antes del despliegue (shift-left).
- **cfn-lint:** valida la sintaxis y las buenas prácticas de las plantillas.
- **Service Catalog:** portafolio de productos **aprobados**; los usuarios solo lanzan lo que está en el catálogo.
- **Firewall Manager:** políticas centrales de WAF, Shield Advanced, security groups (common, content audit, usage audit), Network Firewall, DNS Firewall y firewalls de terceros. Incluye recursos **futuros**.

**Auditoría**

- **Audit Manager:** recolecta evidencia continua y mapea controles a marcos de cumplimiento (PCI, HIPAA, SOC 2…).
- **Artifact:** descarga los **informes de cumplimiento de AWS** (SOC, ISO) y gestiona acuerdos (BAA).
- **Well-Architected Tool:** revisión de la carga frente al pilar de seguridad.

## 🧪 Escenarios de práctica

| Escenario | Solución | Por qué | Trampa |
|---|---|---|---|
| Emparejar soluciones de Config (colección, centralizar, evaluar, remediar, notificar) | Packs · Aggregator · Rules · SSM · User Notifications | Una función cada una | Creer que las rules corrigen |
| 10 reglas en cuentas actuales y futuras + activar Config | Conformance pack desde el **admin delegado de Config** + StackSets desde **management** | Cada cuenta, con el rol correcto | Usar la management account para todo |
| Remediar buckets no conformes, actuales y futuros | Aggregator de alcance org + Lambda que remedia | "Futuros" exige alcance org | Aggregator limitado a las cuentas actuales |
| Etiqueta obligatoria con 3 valores, sin cambios no permitidos | Tag policy con enforcement + SCP `Null` | Valor válido + presencia | Tag policy sin enforcement; Lambda "bloqueando" |
| Impedir borrar buckets en toda la org | SCP | Lo más escalable | Permissions boundary |
| Avisar de plantillas no conformes sin frenar a los desarrolladores | CloudFormation Guard en el pipeline + SNS | Validación previa | `validate-template` (solo sintaxis) |
| Impedir reglas SG `0.0.0.0/0:22` de forma automática | Security Hub → EventBridge → Lambda que borra la regla (o Config + remediación / Firewall Manager) | Actúa sobre la configuración | SCP "que lea el puerto"; Network Firewall |
| Desarrolladores lanzan EC2 con software no aprobado | Portafolio de Service Catalog | Solo productos aprobados | Run Command después de lanzar |


---

[⬅️ Volver al índice](../README.md)
