# Dominio 4 · Identity and Access Management (20 %)

## Tarea 4.1 · Autenticación

| Habilidad | En español | Servicios clave |
|---|---|---|
| 4.1.1 | Identidad para humanos, aplicaciones y sistemas | **IAM Identity Center**, **Cognito**, MFA, integración con IdP |
| 4.1.2 | Emitir credenciales temporales | **STS**, **URLs prefirmadas de S3** |
| 4.1.3 | Troubleshooting de autenticación | CloudTrail, Cognito, permission sets, Directory Service |

## Tarea 4.2 · Autorización

| Habilidad | En español | Servicios clave |
|---|---|---|
| 4.2.1 | Controles de autorización | **Verified Permissions**, IAM paths, **IAM Roles Anywhere**, políticas de recursos cross-account, trust policies |
| 4.2.2 | Estrategias **ABAC** y **RBAC** | Acceso por etiquetas o atributos |
| 4.2.3 | Políticas con mínimo privilegio | **Permissions boundaries**, **session policies** |
| 4.2.4 | Analizar fallos de autorización | **IAM Policy Simulator**, **IAM Access Analyzer** |
| 4.2.5 | Corregir permisos no intencionados | IAM Access Analyzer |

## ✅ Qué saber

**¿Quién se autentica dónde?**

| Identidad | Servicio |
|---|---|
| Empleados con acceso a cuentas de AWS y apps de AWS (por ejemplo, Amazon Q Developer) | **IAM Identity Center** (permission sets + *AWS managed applications*) |
| Usuarios finales de **tu** aplicación | **Cognito user pools** (autenticación) + **identity pools** (credenciales AWS temporales) |
| Cargas fuera de AWS (on-prem) | **IAM Roles Anywhere** (certificados X.509 con un trust anchor, por ejemplo Private CA) |
| Autorización fina **dentro de tu app** | **Verified Permissions** (lenguaje Cedar) |

**IAM Identity Center**

- Fuentes de identidad: directorio propio, **AD** (AD Connector o Managed AD) o **IdP externo** (SAML 2.0 + SCIM opcional).
- **Conectar un IdP externo (orden):**
  1. Descargar la metadata SAML de Identity Center y cargarla en el IdP.
  2. Obtener la metadata SAML del IdP.
  3. Configurar el IdP como fuente de identidad en Identity Center.
  4. (Opcional) SCIM: activarlo en Identity Center (genera endpoint y token) **y** configurarlo en el IdP.
- **Acceso:** se asigna un **grupo o usuario + un permission set + una cuenta**. Si falta la asignación a una cuenta, no hay acceso a esa cuenta.
- Si un permission set referencia una **customer managed policy**, esa política debe existir **con el mismo nombre** en cada cuenta destino.
- Los usuarios federados usan la política de contraseñas **de su IdP** (AD), no la de IAM. Cognito tiene su propia política de contraseñas.

**Evaluación de políticas (orden lógico)**

1. ¿Deny explícito en cualquier política? → **DENY**.
2. SCP / RCP de Organizations → techo de la cuenta.
3. Políticas basadas en recursos.
4. Políticas de identidad.
5. **Permissions boundary** → techo de la entidad.
6. **Session policy** → techo de la sesión.

> Los boundaries y las session policies **solo restringen, nunca conceden**. El permiso efectivo es la **intersección**.

**Cross-account**

- Siempre hacen falta **los dos lados:** trust policy del rol en la cuenta destino **+** `sts:AssumeRole` en la identidad de origen.
- **SCP** limita a **tus** principales. **RCP** limita lo que **cualquier** principal, incluidos los externos, puede hacer con **tus** recursos.
- **Confused deputy:** con proveedores externos se exige `sts:ExternalId` único en la trust policy. Entre servicios se usan `aws:SourceArn` y `aws:SourceAccount`.
- **AWS RAM:** comparte el recurso **con la cuenta**. Qué usuarios lo usan lo decide **IAM en la cuenta consumidora**.

**Credenciales temporales**

- Una **URL prefirmada** dura lo que dure la credencial que la firmó (lo que expire primero). Con el instance profile puede caducar antes; con `AssumeRole` en cada ejecución la duración es conocida.
- No uses access keys de largo plazo en código.

**Otros**

- **IoT Core:** usa `${iot:Connection.Thing.ThingName}` (lo verifica AWS a partir del certificado), nunca `${iot:ClientId}` (lo controla el cliente).
- **Permissions boundary para desarrolladores:** se les permite `iam:CreateRole` solo si adjuntan el boundary (condición `iam:PermissionsBoundary`).
- **Troubleshooting:** revisa Deny en políticas de recursos, permisos del rol, SCP y key policy. Los roles **no** tienen access keys.

## 🧪 Escenarios de práctica

| Escenario | Solución | Por qué | Trampa |
|---|---|---|---|
| Lambda no puede leer objetos con una bucket policy que apunta al bucket | Resource `arn:aws:s3:::bucket/*` | `GetObject` actúa sobre objetos | Poner el ARN de la función como principal |
| Conectar Identity Center a un IdP externo (3 pasos) | Metadata de IC → metadata del IdP → configurar la fuente | Intercambio y luego configuración | Rol IAM con trust al "endpoint del IdP" |
| Acceso centralizado a Amazon Q Developer | Identity Center + AWS managed application | Identidad de empleados | Identity pool (es de Cognito) |
| Un grupo de AD accede a todas las cuentas menos a una | Asignar el grupo a esa cuenta con un permission set | La asignación es por cuenta | Permissions boundary "en la cuenta" |
| Falla la asignación de un permission set con una CMP | Crear la CMP con el mismo nombre en cada cuenta | Se referencia por nombre | "Conflicto de políticas" |
| Longitud mínima de contraseña (IAM federado con AD + Cognito) | Política de Cognito + política del AD | Cada uno autentica a los suyos | Política de IAM o SCP |
| URL prefirmada que caduca antes de 1 h | `AssumeRole` en cada ejecución | Credenciales con duración conocida | Access keys embebidas |
| Usuario IAM que asume un rol en **otra organización** | `sts:AssumeRole` en el usuario + trust policy en el rol | Dos lados obligatorios | Pensar que las SCP del dueño controlan al externo |
| Proveedor SaaS asume roles de varios clientes | `sts:ExternalId` único por cliente | Evita el confused deputy | Usar el ID de cuenta como external ID |
| Desarrolladores crean roles con un máximo de permisos | Condición: crear el rol solo con el boundary adjunto | Techo por entidad | SCP (limita toda la cuenta) |
| EC2 ya no lee SQS tras cambios IAM | Revisar Deny en la política de la cola + permisos del rol | Evaluación de políticas | Dar FullAccess; "access key del rol" |
| IoT: un troyano manipula el client ID | Client ID = nombre del thing + variable `ThingName` en la política | Dato verificado por AWS | `${iot:ClientId}` |
| Compartir un pool de IPAM con RAM solo a ciertos principales | AWS managed permission + IAM en la cuenta consumidora | RAM comparte a la cuenta; IAM filtra a las personas | Customer managed permission con `aws:PrincipalTag` |
| EC2 pierde acceso a KMS aunque IAM está bien | SCP que deniega KMS, o key policy sin el statement que habilita IAM | Key policy y SCP pueden anular IAM | La rotación automática |


---

[⬅️ Volver al índice](../README.md)
