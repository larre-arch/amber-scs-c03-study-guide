# Conceptos profundos

## 7.1 "S3 llama a KMS en nombre del usuario"

Con SSE-KMS, el flujo de un `GetObject` es:

1. El usuario pide el objeto a S3.
2. S3 valida `s3:GetObject`.
3. S3 pide a KMS descifrar la data key **usando la identidad del usuario**.
4. KMS evalúa la key policy (+ IAM) **del usuario**.
5. Si falla, el resultado es `AccessDenied` aunque los permisos de S3 estén bien.

> **Analogía:** S3 es el mensajero. KMS te pregunta **a ti** si tienes permiso, no al mensajero.
> Lo mismo pasa con EBS: quien lanza una instancia desde una AMI cifrada necesita permisos KMS. Si no los tiene, la instancia "arranca y se termina" con `Client.InternalError`.

## 7.2 Connection tracking en security groups

- Los SG son *stateful* y **rastrean** las conexiones. Una conexión rastreada **sigue viva** aunque borres la regla que la permitió.
- Hay flujos que **no se rastrean**: cuando una regla permite todo el tráfico desde `0.0.0.0/0` y existe la regla equivalente en sentido contrario. Esos flujos **se cortan de inmediato** al eliminar la regla.
- **Truco de aislamiento:** agregar allow-all entrada y salida (las conexiones pasan a no rastreadas) → borrarlo → dejar solo el acceso forense.
- Las **NACL** sí cortan conexiones existentes, pero afectan a **toda la subred**.

## 7.3 Puertos efímeros y NACL

Toda conexión tiene dos puertos: el del servidor (fijo, por ejemplo 443) y el del cliente (aleatorio, **efímero**). La respuesta vuelve **al puerto efímero**. Como la NACL es stateless, necesita una regla de entrada **1024–65535** para las respuestas. Si quieres bloquear un puerto dentro de ese rango (por ejemplo 3306), el **deny debe tener un número menor** que el allow.

## 7.4 Session policy vs permissions boundary

| | Session policy | Permissions boundary |
|---|---|---|
| Dónde vive | Se envía en `AssumeRole` | Adjunta al usuario o rol |
| Alcance | **Por sesión** | Fijo para la entidad |
| ¿Concede permisos? | No (intersección) | No (intersección) |
| Caso típico | Permisos dinámicos por tarea o incidente | Límite para que los desarrolladores no escalen privilegios |

## 7.5 Revocar sesiones de un rol

- **IAM → Roles → Revoke active sessions** crea `AWSRevokeOlderSessions`:

```json
{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": { "DateLessThan": { "aws:TokenIssueTime": "<fecha-hora>" } }
}
```

- Invalida las credenciales emitidas antes de esa fecha, **estén donde estén** (incluso en caché o fuera de AWS).
- La instancia legítima obtiene credenciales nuevas automáticamente, así que también hay que aislarla.

## 7.6 Lambda + S3: lo que pide el examen vs la buena práctica

- **En el examen:** `s3:GetObject` necesita el recurso `bucket/*`, no el ARN del bucket.
- **En la vida real:** Lambda firma con su **rol de ejecución**, no como `lambda.amazonaws.com`.
  - Misma cuenta: basta con la política IAM del rol.
  - Entre cuentas: política IAM del rol + bucket policy con el **ARN del rol**.
- Suma `kms:Decrypt` si el bucket usa SSE-KMS, Block Public Access, un Deny con `aws:SecureTransport = false` y *Bucket owner enforced*.

## 7.7 Claves KMS multirregión

- Tienen una primaria y réplicas con el **mismo ID** (`mrk-…`) y el mismo material, pero **cada una es un recurso independiente** (estado, key policy y ciclo de vida propios).
- La primaria no se elimina mientras tenga réplicas: queda en `PendingReplicaDeletion`.
- Deshabilitar la primaria **no** deshabilita las réplicas.

## 7.8 Variables de política seguras en IoT

| Variable | Quién la controla | ¿Segura? |
|---|---|---|
| `${iot:ClientId}` | El cliente | ❌ |
| `${iot:Connection.Thing.ThingName}` | AWS (a partir del certificado) | ✅ |

Regla general: **nunca construyas permisos con datos que envía el cliente.**

## 7.9 AWS RAM: dos niveles

1. **Cuenta dueña:** el *resource share* y el permiso RAM definen **qué acciones** recibe **la cuenta** consumidora.
2. **Cuenta consumidora:** **IAM** decide **qué identidades** pueden usar ese acceso.

## 7.10 CloudFront → ALB: capas de protección

| Capa | Mecanismo | Qué garantiza |
|---|---|---|
| Red | Prefix list administrada de CloudFront en el SG | Solo IPs de CloudFront (de **cualquier** distribución) |
| Aplicación | Header secreto exigido por el ALB | Solo **tu** distribución |
| Arquitectura | **VPC Origins** (ALB interno) | El ALB ni siquiera es público |


---

[⬅️ Volver al índice](../README.md)
