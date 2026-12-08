# Dominio 5 · Data Protection (18 %)

## Tarea 5.1 · Datos en tránsito

| Habilidad | En español | Ejemplos |
|---|---|---|
| 5.1.1 | Exigir cifrado al conectarse | **Security policies de ELB**, forzar TLS (`aws:SecureTransport`, `rds.force_ssl`) |
| 5.1.2 | Acceso seguro y privado | **PrivateLink**, VPC endpoints, **Client VPN**, **Verified Access** |
| 5.1.3 🆕 | Cifrado entre recursos | Tráfico entre nodos de EMR, EKS y SageMaker AI; **cifrado Nitro** |

## Tarea 5.2 · Datos en reposo

| Habilidad | En español | Ejemplos |
|---|---|---|
| 5.2.1 | Cifrado en reposo según requisitos | Elegir **CloudHSM o KMS**, cifrado **client-side o server-side** |
| 5.2.2 | Integridad de los datos | **S3 Object Lock**, **Glacier Vault Lock**, versionado, firma de código, validación de archivos (CloudTrail digest) |
| 5.2.3 | Ciclo de vida y retención | S3 Lifecycle, Object Lock, EFS Lifecycle, backups de FSx for Lustre |
| 5.2.4 | Replicación y backup seguros | **Data Lifecycle Manager**, **AWS Backup**, protección contra ransomware, DataSync |

## Tarea 5.3 · Datos confidenciales, credenciales, secretos y claves

| Habilidad | En español | Ejemplos |
|---|---|---|
| 5.3.1 | Gestión y rotación de secretos | **Secrets Manager** |
| 5.3.2 | Material de clave importado y external key stores | Importar, rotar y gestionar; **XKS** |
| 5.3.3 🆕 | Diferencias entre material importado y generado por AWS | Ver la tabla de abajo |
| 5.3.4 🆕 | **Enmascarar datos sensibles** | Data protection policies de **CloudWatch Logs**, protección de mensajes de **SNS** |
| 5.3.5 🆕 | Claves y certificados en una o varias regiones | CMK multirregión, **AWS Private CA** |

## ✅ Qué saber

**AWS KMS**

| Tipo de clave | Key policy editable | Compartible entre cuentas | Rotación |
|---|---|---|---|
| AWS owned | No | No | AWS |
| AWS managed (`aws/s3`, `aws/rds`…) | **No** | **No** | Automática (anual) |
| **Customer managed** | **Sí** | **Sí** (vía key policy) | Opcional, automática configurable u on-demand |

- La **key policy** es la fuente principal de autorización. IAM solo cuenta si la key policy lo habilita (statement `"Principal": {"AWS": "arn:aws:iam::<cuenta>:root"}`).
- Las claves **son regionales** y **nunca se exportan**. Para usar la misma clave en varias regiones existen las **multirregión** (`mrk-`).
- **Eliminación:** espera de **7 a 30 días**; no existe el borrado inmediato. Una primaria multirregión espera a que se eliminen sus réplicas.
- **Compartir snapshots cifrados** (RDS, EBS) con otra cuenta: hace falta una **CMK** compartida por key policy. Las snapshots cifradas con `aws/rds` no se pueden compartir.
- **Servicios que cifran en tu nombre** (S3, EBS): llaman a KMS **con la identidad de quien hace la petición**, así que **esa identidad** necesita `kms:Decrypt` o `kms:GenerateDataKey`.
- **VPC endpoint de KMS** + `aws:SourceVpce` en la key policy = tráfico privado.

**🆕 Material importado vs generado por AWS (5.3.3)**

| | Generado por AWS (`AWS_KMS`) | Importado (`EXTERNAL`) |
|---|---|---|
| Quién lo genera | KMS | Tú, fuera de AWS |
| Durabilidad | AWS la garantiza | **Tú** debes guardar una copia |
| Expiración | No | Puedes fijar una fecha de expiración |
| Borrar solo el material | No (solo programar la eliminación de la clave) | **Sí, de inmediato** (`DeleteImportedKeyMaterial`) |
| Recuperar | — | Reimportando **exactamente el mismo** material |
| Rotación | Automática u on-demand | On-demand manual (o rotación "manual" creando una clave nueva y cambiando el alias). Revisa la documentación vigente |
| Usar otro material | — | **No se puede**: la clave queda ligada a su material original |

> **Clave:** si una clave queda inutilizable porque su material **expiró o se borró**, la única solución es **reimportar el mismo material**. Las snapshots también dependen de esa clave.

**Key stores**

| Opción | Cuándo |
|---|---|
| KMS estándar | Por defecto: HSM multi-tenant validados FIPS |
| **Custom key store (CloudHSM)** | Material en **tu** clúster single-tenant, usando las APIs de KMS. Exige **al menos 2 HSM** en AZ distintas para alta disponibilidad |
| **External key store (XKS)** | El material queda **fuera de AWS** (HYOK), detrás de un proxy XKS |
| **CloudHSM directo** | Control total con PKCS#11, JCE o CNG. **Las operaciones criptográficas no se autorizan con IAM** (usuarios CU del HSM). Para compartirlo, se comparte la **subred por RAM** + SG |

Para auditar el uso de cualquier clave KMS, incluidas las de custom key store: **CloudTrail**.

**Secretos**

| | Secrets Manager | Parameter Store (SecureString) |
|---|---|---|
| Rotación automática | **Sí** (nativa para RDS, Redshift y DocumentDB; Lambda para el resto) | No |
| Replicación entre regiones | **Sí** (cifrado con una clave **de la región destino**) | No |
| Costo | Por secreto y por llamadas | Gratis en el nivel estándar |
| Elegir cuando… | Hay rotación, multirregión o RDS | Lo pide **"MOST cost-effective"** sin rotación |

- **ECS:** el acceso a secretos se da con el **task role**; ECS puede inyectar el secreto como variable al iniciar la tarea.

**S3 y cifrado**

| Tipo | ¿Usa KMS? | ¿El usuario necesita permisos KMS? |
|---|---|---|
| SSE-S3 (por defecto) | No | No |
| SSE-KMS | Sí | Sí (`GenerateDataKey` para subir, `Decrypt` para leer) |
| DSSE-KMS | Sí (doble capa) | Sí |
| SSE-C | No (la clave la envía el cliente) | No |

**Integridad y retención (anti-ransomware)**

- **S3 Object Lock** (WORM): modo **governance** (se puede saltar con permiso especial) o **compliance** (nadie puede, ni root), además de *legal hold*.
- **Glacier Vault Lock**: política inmutable para un vault.
- **AWS Backup Vault Lock** (modos governance o compliance) y **logically air-gapped vaults**. Copias cross-account y cross-region.
- **Validación de integridad de logs de CloudTrail** con archivos *digest*.
- **Data Lifecycle Manager:** automatiza snapshots de EBS y AMIs, incluida la copia a otra región o cuenta.

**🆕 Enmascarar datos (5.3.4)**

- **CloudWatch Logs data protection policies:** detectan y **enmascaran** PII y credenciales con *managed data identifiers*. Para ver el dato original hace falta el permiso `logs:Unmask`.
- **Amazon SNS message data protection:** políticas que **auditan**, **deniegan** o **desidentifican** (enmascaran o eliminan) datos sensibles en los mensajes.

**🆕 Certificados (5.3.5)**

- **ACM:** certificados públicos gratis para ALB, CloudFront y API Gateway, con renovación automática. **No se exporta** la clave privada de los certificados públicos.
- **AWS Private CA:** jerarquía de CA privada para mTLS, IoT, Roles Anywhere, etc. Modo general o de certificados de corta duración. Se comparte entre cuentas con **RAM**.

**🆕 Cifrado entre nodos (5.1.3)**

- **EMR:** *security configuration* con cifrado en tránsito (certificados TLS).
- **SageMaker AI:** *inter-container traffic encryption* en entrenamiento distribuido.
- **EKS y EC2:** algunos tipos de instancia **Nitro** cifran automáticamente el tráfico entre instancias compatibles; para cifrado de extremo a extremo, usa mTLS o service mesh.

## 🧪 Escenarios de práctica

| Escenario | Solución | Por qué | Trampa |
|---|---|---|---|
| Claves generadas en un custom key store de CloudHSM + auditoría | KMS con custom key store + CloudTrail | CloudTrail registra cada uso | GuardDuty o Athena como "auditoría" |
| Control del material, alta disponibilidad, APIs de KMS | CloudHSM con **2 HSM** + custom key store | Requisito de HA | Un solo HSM |
| Otra cuenta necesita usar el CloudHSM central | Compartir la **subred** por RAM + SG por IP | El acceso es por red + usuario CU | Rol cross-account de IAM |
| Snapshots RDS cifradas para 2 cuentas de DR | CMK compartida por key policy | `aws/rds` no se comparte | "Copiar" la clave con Lambda |
| Credenciales de RDS en el código de una app ECS | Secrets Manager + task roles | Rotación nativa + mínimo privilegio | Parameter Store (sin rotación) |
| Secretos en 2 regiones, baja latencia, tolerante a caída | Replicación de Secrets Manager con la clave de cada región | Claves regionales | Usar la CMK de us-east-1 en us-west-1 |
| Token cifrado para Lambda al **menor costo** | Parameter Store SecureString | Sin costo por secreto | Secrets Manager |
| Se borró el material importado y el volumen EBS no se puede adjuntar | Reimportar el **mismo** material | Solo él descifra la data key | Restaurar desde una snapshot |


---

[⬅️ Volver al índice](../README.md)
