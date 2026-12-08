# Dominio 2 · Incident Response (14 %)

## Tarea 2.1 · Diseñar y probar un plan de respuesta

| Habilidad | En español | Servicios clave |
|---|---|---|
| 2.1.1 | Planes de respuesta y runbooks | SSM **OpsCenter**, notebooks de SageMaker AI |
| 2.1.2 | Preparar los servicios para incidentes (acceso, herramientas, menor radio de impacto) | Protecciones de **Shield Advanced**, roles de respuesta, cuentas forenses |
| 2.1.3 | Probar la eficacia del plan | **AWS Fault Injection Service**, **AWS Resilience Hub** |
| 2.1.4 | Remediar incidentes de forma automática | Systems Manager, **Automated Forensics Orchestrator for EC2**, Step Functions, **Application Recovery Controller**, Lambda |

## Tarea 2.2 · Responder a eventos de seguridad

| Habilidad | En español | Ejemplos |
|---|---|---|
| 2.2.1 | Capturar y guardar logs como evidencia forense | Snapshots de EBS, memoria, logs en un bucket inmutable |
| 2.2.2 | Buscar y correlacionar logs entre servicios | CloudTrail Lake, Athena, Security Lake, Detective |
| 2.2.3 🆕 | **Validar hallazgos** para medir alcance e impacto | ¿Es un falso positivo? ¿Qué tocó? |
| 2.2.4 | Contener, erradicar y recuperar | Aislamiento de red, revocar credenciales, restaurar backups |
| 2.2.5 | Análisis de causa raíz | Amazon Detective |

## ✅ Qué saber

**Ciclo de respuesta:** preparar → detectar y analizar → **contener** → erradicar → recuperar → lecciones aprendidas.

**Contención por tipo de recurso**

| Recurso comprometido | Contención | Detalle clave |
|---|---|---|
| **Credenciales temporales de un rol** (EC2, Lambda) | IAM → Roles → **Revoke active sessions** | Agrega `AWSRevokeOlderSessions`: Deny `*` si `aws:TokenIssueTime` es anterior a la fecha. Funciona aunque el atacante use las credenciales **fuera** de AWS |
| **Access key de un usuario IAM** | **Desactivarla** (no basta con crear otra) | Un usuario puede tener 2 keys activas; el credential report muestra `access_key_N_last_used_*` |
| **Usuario de Identity Center** | Deshabilitar el acceso en Identity Center | Investigar con CloudTrail Lake (event data store) |
| **Instancia EC2** | SG de aislamiento + snapshot de EBS + memoria + etiquetar | Ver *connection tracking* en la [sección 7](../referencia/conceptos-profundos.md) |
| **Clave KMS del atacante** | Deshabilitar y programar eliminación (mínimo **7 días**) | Prefijo `mrk-` = multirregión: hay que eliminar **las réplicas** |

- **Orden correcto ante credenciales robadas de una instancia:** 1) revocar sesiones → 2) aislar la instancia para que no le roben credenciales nuevas → 3) preservar evidencia → 4) investigar → 5) corregir la causa (por ejemplo, **IMDSv2** obligatorio).
- **Automatización típica:** GuardDuty → **EventBridge** → Lambda / SSM Automation / Step Functions. GuardDuty **no** invoca Lambda directamente, y Config **no** genera eventos de amenazas.
- **Security Hub custom actions (orden):** 1) crear la custom action (genera un ARN) → 2) regla de EventBridge que la escuche y llame a Lambda → 3) seleccionar la action sobre los hallazgos. Los *filter sets* son solo vistas de la consola.
- **Recuperación:** RDS con backups automáticos permite **point-in-time restore** al segundo (eliges justo antes del ataque); un snapshot implica perder datos.
- **DR desde servidores on-prem** con RTO bajo y replicación continua: **AWS Elastic Disaster Recovery**.
- **Permisos dinámicos para el equipo de respuesta:** rol con el máximo de permisos + **session policy** por incidente (intersección). Un rol sin permisos + session policy da **cero** permisos.
- **Preparación DDoS:** Shield Advanced + protecciones por recurso + health checks de Route 53 + acceso del **SRT** (Shield Response Team) + *proactive engagement*.

## 🧪 Escenarios de práctica

| Escenario | Solución | Por qué | Trampa |
|---|---|---|---|
| Un atacante descarga S3 con credenciales temporales robadas de EC2 | Revocar las sesiones del rol | Invalida al instante esas credenciales | Aislar la instancia (las credenciales ya salieron); denegar a todos (frena el negocio) |
| GuardDuty `InstanceCredentialExfiltration`: ¿primer paso? | Revocar las sesiones del instance profile | Corta el vector | SG, Inspector o inventario SSM |
| Access key publicada en un repositorio público | Desactivar la key + credential report | Corta el uso y muestra el último uso | Access Analyzer ("quién la usó"); GuardDuty no bloquea |
| Usuario de Identity Center comprometido; revisar 7 días en toda la org | Deshabilitarlo en Identity Center + consultar el event data store | Herramientas nativas | Athena sobre S3 (más trabajo) |
| Restaurar RDS al instante previo al ataque | Point-in-time restore un minuto antes | Granularidad al segundo | El snapshot más cercano (pérdida de datos) |
| Al aislar EC2, la sesión SSH del atacante sigue viva | Agregar allow-all 0.0.0.0/0 entrada y salida y luego borrarlo | Convierte la conexión en *untracked* y se corta | NACL (afecta a toda la subred y al forense) |
| Aislar automáticamente instancias que minan criptomonedas | EventBridge sobre `CryptoCurrency:EC2/*` → Lambda | Patrón estándar | GuardDuty invocando Lambda; Config detectando minería |
| La clave KMS del atacante sigue usable tras programar su borrado | Programar el borrado de **las réplicas** en otras regiones (7 días) | `mrk-` → la primaria espera a las réplicas | Usar root o dar `kms:*` |
| Permisos mínimos para incidentes simultáneos | Política amplia en el rol + session policy | Permisos distintos por sesión | Permissions boundary (fijo) |
| AMI forense cifrada: la instancia arranca y se termina | Dar `kms:Decrypt` al rol federado en la key policy | EBS descifra en nombre de quien lanza | `ec2:StartInstances` o `kms:DescribeKey` |
| DR para servidores on-prem, RTO < 1 h y automatizado | AWS Elastic Disaster Recovery | Replicación continua por bloques | AWS Backup "directo" |


---

[⬅️ Volver al índice](../README.md)
