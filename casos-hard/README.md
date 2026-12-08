# 🔥 Casos difíciles: análisis completo

Estos son los escenarios que generaron más debate durante la preparación: la "respuesta más votada" de la comunidad estaba equivocada, hubo que corregir un primer análisis o la trampa es especialmente buena.

Cada caso sigue el formato de estudio del equipo:

1. **Escenario**: qué está pasando.
2. **Necesidad**: qué hay que lograr.
3. **Elementos del problema**: lista breve.
4. **Restricciones**: lo que descarta opciones.
5. **Análisis de opciones**: cada opción en orden, con ✅ o ❌ y el porqué.
6. **Lección**: la regla que te llevas.

> 📌 Los escenarios están **redactados con nuestras palabras** a partir de casos de práctica. No son preguntas reales del examen.
> Este repositorio es **privado del equipo Amber**: no copies su contenido a sitios públicos.

| # | Caso | Dominio | Por qué es difícil |
|---|---|---|---|
| 1 | [IPAM + RAM solo para ciertos usuarios](#caso-1--compartir-un-pool-de-ipam-con-ram-solo-a-ciertos-usuarios) | IAM / Governance | La comunidad vota 100 % la opción incorrecta |
| 2 | [AssumeRole hacia otra organización](#caso-2--asumir-un-rol-en-una-cuenta-de-otra-organización) | IAM | SCP vs RCP; corrección del primer análisis |
| 3 | [Impedir reglas SG abiertas al puerto 22](#caso-3--impedir-reglas-de-security-group-abiertas-al-puerto-22) | Governance | La SCP "preventiva" no se puede implementar |
| 4 | [Exfiltración S3 con credenciales robadas](#caso-4--exfiltración-desde-s3-con-credenciales-temporales-robadas) | Incident Response | Tres opciones parecen razonables |
| 5 | [La sesión SSH que no muere al aislar](#caso-5--aislar-una-instancia-y-la-sesión-ssh-sigue-viva) | Incident Response | Connection tracking poco conocido |
| 6 | [Access keys publicadas en un repositorio](#caso-6--access-keys-publicadas-en-un-repositorio-público) | Incident Response | El credential report sí sirve |
| 7 | [Ordering: Identity Center + IdP externo](#caso-7--ordering-iam-identity-center-con-un-idp-externo) | IAM | La comunidad propone otro orden |
| 8 | [Ordering: Security Hub custom action](#caso-8--ordering-security-hub-custom-action-para-aislar-ec2) | Incident Response | La respuesta "oficial" del banco no coincide con AWS |
| 9 | [Lambda + bucket policy](#caso-9--lambda-no-puede-leer-objetos-de-s3) | IAM | La respuesta es necesaria pero no suficiente |
| 10 | [Conformance pack + StackSets](#caso-10--10-reglas-de-config-en-cuentas-actuales-y-futuras) | Governance | Dos opciones "funcionan" |
| 11 | [Token SaaS al menor costo](#caso-11--token-cifrado-para-lambda-al-menor-costo) | Data Protection | Secrets Manager parece lo obvio |
| 12 | [Session policy vs boundary](#caso-12--permisos-dinámicos-para-incidentes-simultáneos) | IAM / IR | Un rol vacío + session policy no funciona |
| 13 | [AMI forense que arranca y muere](#caso-13--la-ami-forense-arranca-y-se-termina) | Data Protection / IR | Síntoma poco intuitivo |
| 14 | [Clave KMS `mrk-` que no muere](#caso-14--la-clave-kms-del-atacante-sigue-usable) | IR / Data Protection | Hay que leer el ID de la clave |
| 15 | [Solo tráfico desde CloudFront](#caso-15--que-las-instancias-solo-reciban-tráfico-de-cloudfront) | Infrastructure | El "SG de CloudFront" no existe |
| 16 | [Etiqueta obligatoria con valores aprobados](#caso-16--etiqueta-costcenter-obligatoria-con-3-valores) | Governance | Las tag policies no exigen que la etiqueta exista |
| 17 | [Acceso a KMS perdido con IAM correcto](#caso-17--ec2-pierde-acceso-a-una-clave-kms-aunque-iam-está-bien) | Data Protection | Key policy y SCP por encima de IAM |

---

## Caso 1 · Compartir un pool de IPAM con RAM solo a ciertos usuarios

**Escenario.** Una empresa con AWS Organizations quiere compartir un **pool de IPAM** de la cuenta de infraestructura con la cuenta de desarrollo usando **AWS RAM**, con **mínimo privilegio**: solo **algunas identidades IAM** de desarrollo deben poder operar el pool.

**Necesidad.** Compartir el recurso y limitar **qué personas** de la cuenta destino lo usan.

**Elementos del problema**
- Cuenta dueña del recurso (infraestructura).
- Cuenta consumidora (desarrollo).
- Permiso de RAM (qué acciones recibe la cuenta).
- Políticas IAM en la cuenta consumidora.

**Restricciones**
- Debe usarse RAM.
- El filtro es **por identidad** dentro de la cuenta consumidora.

**Análisis de opciones**
- **Customer managed permission de RAM con acciones de escritura + condición `aws:PrincipalTag`** ❌ — Parece la más estricta, y la comunidad la votó al 100 %. Pero RAM concede acceso **a la cuenta**; un permiso de RAM no sirve para elegir principales individuales de la cuenta consumidora mediante sus etiquetas.
- **AWS managed permission + políticas IAM en la cuenta de desarrollo** ✅ — El permiso administrado da el acceso adecuado a nivel de recurso para la cuenta, y dentro de ella **IAM** decide qué usuarios o roles operan el pool. Así se aplica el mínimo privilegio en el nivel correcto.
- **SCP en la cuenta de desarrollo + políticas basadas en recursos en el pool** ❌ — Las SCP fijan un techo para **toda** la cuenta, no conceden acceso a identidades concretas, y el pool no se controla así.
- **Customer managed permission con acceso total + política de VPC endpoint** ❌ — Acceso total contradice el mínimo privilegio, y una endpoint policy solo afecta al tráfico que pasa por ese endpoint.

**Lección.** RAM le abre la puerta del edificio **a la empresa**; IAM, dentro de esa empresa, decide **qué empleados** entran.

---

## Caso 2 · Asumir un rol en una cuenta de otra organización

**Escenario.** Un usuario IAM de una empresa con Organizations necesita usar un rol para acceder a recursos en una cuenta que pertenece a **otra organización**. Hay que elegir **dos** pasos.

**Necesidad.** Habilitar el acceso entre cuentas de organizaciones distintas.

**Elementos del problema**
- Usuario IAM en la cuenta de origen.
- Rol en la cuenta de destino (otra organización).
- Trust policy del rol.
- SCP de ambas organizaciones.

**Restricciones**
- Una política de identidad solo se adjunta a identidades **de su propia cuenta**.
- Las relaciones de confianza se definen en la **trust policy del rol**.

**Análisis de opciones**
- **Política de identidad que permite `sts:AssumeRole` (hacia la cuenta de los recursos), adjunta al usuario** ✅ — El usuario necesita permiso para llamar a `AssumeRole` sobre el ARN del rol. *Primero la descartamos por leer que la política se creaba "en" la otra cuenta; la lectura correcta es "hacia" esa cuenta.*
- **Asegurar que las SCP de la organización dueña de los recursos permitan `sts:AssumeRole`** ❌ — *Fue nuestra primera elección y estaba mal.* Las SCP solo gobiernan a los principales **de su propia organización**; la llamada la origina un usuario externo. Para limitar a principales externos sobre tus recursos existen las **RCP**.
- **Crear el rol en la cuenta de los recursos con una trust policy que permita al usuario** ✅ — El otro lado obligatorio: STS valida la solicitud contra la trust policy.
- **"Establecer una relación de confianza entre el usuario y la cuenta"** ❌ — No existe como mecanismo; la confianza se expresa en la trust policy.
- **Crear un rol en la cuenta del usuario con `sts:AssumeRole`** ❌ — El rol debe estar donde están los recursos.

**Lección.** Acceso entre cuentas = **trust policy** (destino) + **`sts:AssumeRole`** en la identidad (origen). **SCP** limita a *tus* principales; **RCP** protege *tus recursos* frente a cualquiera.

---

## Caso 3 · Impedir reglas de security group abiertas al puerto 22

**Escenario.** Organización con Security Hub activo en todas las cuentas y regiones. Ninguna regla de SG abre el **puerto 22 a 0.0.0.0/0**, y el ingeniero quiere un sistema **automático** que impida que se creen.

**Necesidad.** Que no existan reglas SSH abiertas a internet.

**Elementos del problema**
- Riesgo: SG con 0.0.0.0/0 en el puerto 22.
- Security Hub ya habilitado.
- Debe ser automático.

**Restricciones**
- No basta con avisar.
- Se actúa sobre la **configuración** (la regla), no sobre el tráfico.
- Hay que saber qué puede hacer realmente cada servicio.

**Análisis de opciones**
- **Organization trail → CloudWatch Logs → metric filter → alarma → SNS al correo** ❌ — Solo avisa; la regla sigue creada.
- **EventBridge filtra los hallazgos de Security Hub sobre puerto 22 abierto → Lambda que elimina la regla** ✅ — Automático y aprovecha Security Hub. Tiene una ventana de segundos entre la creación y el borrado, pero es la única opción que actúa sobre la regla y **se puede implementar**.
- **SCP que impida crear reglas con 0.0.0.0/0 en el puerto 22** ❌ — La trampa más atractiva. **No existe una condition key** que lea el puerto o el CIDR de una regla de SG; una SCP solo podría bloquear **todas** las modificaciones de SG.
- **Network Firewall que bloquee todo el tráfico entrante al 22** ❌ — Filtra tráfico, no configuración: la regla mal hecha sigue existiendo, y solo ve el tráfico enrutado por el firewall. *Al defenderlo, también dijimos que "bloquea SSH legítimo", pero el enunciado no menciona SSH legítimo, así que ese argumento no vale.*

**Si las opciones fueran libres (solución en capas)**
1. **SCP** que solo permita modificar SG a un rol de despliegue.
2. **Validación previa** con CloudFormation Guard o Hooks (controles proactivos de Control Tower).
3. **Firewall Manager** (content audit) que elimine lo que se escape.

**Lección.** Si la pregunta habla de *"creation of security group rules"*, la respuesta actúa sobre la **configuración**. Y "SCP que lee puertos" = trampa.

---

## Caso 4 · Exfiltración desde S3 con credenciales temporales robadas

**Escenario.** Empresa de salud con millones de registros con PII en S3 (cientos de TB). GuardDuty lanza `Exfiltration:S3/AnomalousBehavior`: un atacante usa **credenciales temporales** robadas de una EC2 cuyo rol tiene `s3:GetObject`. Ya está descargando datos, y el arreglo de desarrollo tardará **4 horas**.

**Necesidad.** Detener **de inmediato** las descargas del atacante.

**Elementos del problema**
- Credenciales temporales del instance profile, usables desde **cualquier lugar**.
- Exfiltración en curso.
- Datos muy sensibles.
- La corrección definitiva tarda 4 h.

**Restricciones**
- Inmediato.
- Atacar el vector real: las **credenciales**.

**Análisis de opciones**
- **Revocar las sesiones temporales del rol del instance profile** ✅ — "Revoke active sessions" agrega `AWSRevokeOlderSessions` (Deny `*` si `aws:TokenIssueTime` es anterior a ahora). Las credenciales robadas dejan de funcionar al instante, **aunque estén en caché o se usen fuera de AWS**. La instancia legítima obtiene credenciales nuevas sola.
- **Cuarentena de la EC2 con un SG sin reglas** ❌ — Buena práctica forense, pero el atacante **ya sacó** las credenciales y las usa desde su máquina. Además, el SG no corta conexiones ya rastreadas.
- **Activar Macie + Object Lock en lo que marque** ❌ — Macie clasifica datos y Object Lock impide borrar o sobrescribir, **no leer**.
- **Bucket policy temporal que niega la lectura a todos** ❌ — Detiene al atacante, pero también a **todas** las aplicaciones legítimas durante 4 horas en una empresa de salud. Cuando existe una acción **dirigida al vector exacto**, esa es la esperada.

**Argumentos de la comunidad que no se sostienen**
- *"No sirve porque el atacante tiene credenciales en caché"*: la revocación **deniega** las peticiones firmadas con ese token; la caché no importa.
- *"El atacante vuelve a asumir el rol"*: no puede hacer `AssumeRole` sobre un rol de instancia. Sí podría robar credenciales nuevas desde la instancia, y por eso después hay que aislarla.

**Lección.** Orden real: **revocar → aislar → preservar evidencia → investigar → corregir (IMDSv2)**.

---

## Caso 5 · Aislar una instancia y la sesión SSH sigue viva

**Escenario.** En una prueba de aislamiento, el ingeniero (simulando al atacante) abre SSH, borra las reglas del SG de la instancia y deja solo SSH para el equipo forense. **La sesión SSH sigue funcionando**, pero un ping nuevo se bloquea. Cada instancia tiene **su propio SG** y en la subred hay **varias instancias**.

**Necesidad.** Cortar también las conexiones **ya abiertas**, sin afectar a otras instancias ni al forense.

**Elementos del problema**
- SG dedicado por instancia.
- Subred compartida.
- Acceso forense obligatorio.
- **Connection tracking**: los SG son stateful, y una conexión rastreada sobrevive al borrar la regla.

**Restricciones**
- No afectar a la subred.
- No depender de controles **dentro** de la instancia comprometida.

**Análisis de opciones**
- **Agregar reglas allow-all 0.0.0.0/0 de entrada y salida, y borrarlas de inmediato** ✅ — Con todo permitido en ambas direcciones, AWS **deja de rastrear** esos flujos; un flujo **no rastreado** se corta en cuanto se elimina la regla. Solo se toca el SG de esa instancia. *Matiz:* funciona bien con conexiones activas; con conexiones inactivas puede no ser inmediato.
- **Quitar la regla del 22 y dar acceso forense por Session Manager** ❌ — Buena idea para el forense, pero no corta la sesión SSH ya rastreada.
- **NACL con deny total de entrada y salida en la subred** ❌ — Sí corta conexiones existentes (es stateless), pero afecta a **todas** las instancias de la subred y bloquea **también al forense**. Por eso el enunciado menciona que hay varias instancias por subred.
- **Documento SSM que pone un firewall de host** ❌ — El control queda dentro de una instancia comprometida (el atacante podría quitarlo) y además bloquea al forense.

**Lección.** Rastreada = sobrevive; no rastreada = muere al quitar la regla. Los votos de la comunidad estaban repartidos entre las 4 opciones: manda la documentación de *connection tracking*.

---

## Caso 6 · Access keys publicadas en un repositorio público

**Escenario.** Un equipo publicó en un repositorio público código que contiene la **access key y secret key** de un usuario IAM con acceso a recursos internos.

**Necesidad.** (1) **Saber si alguien las usó** y (2) **impedir más uso**. Se eligen dos opciones.

**Elementos del problema**
- Credenciales permanentes de un usuario IAM.
- Exposición pública.
- Detección + contención.

**Restricciones**
- Una opción debe detectar y la otra contener.

**Análisis de opciones**
- **IAM Access Analyzer para saber a qué se accedió y quién usó las claves** ❌ — Access Analyzer detecta recursos compartidos externamente, accesos no usados y valida políticas. **No** reconstruye quién usó una key (eso es CloudTrail, que no está entre las opciones).
- **Desactivar la access key expuesta** ✅ — Toda llamada firmada con ella se rechaza al instante. Desactivar (no borrar) permite conservarla para la investigación.
- **Regla de GuardDuty que bloquee la key** ❌ — GuardDuty detecta; **no bloquea**.
- **Crear una access key nueva** ❌ — Un usuario puede tener **dos** keys activas: la filtrada sigue funcionando.
- **Credential report para revisar el último uso** ✅ — *Objeción del equipo: "solo dice el último login".* No es así: el reporte incluye `access_key_1_last_used_date`, `_region` y `_service`, que miden **llamadas a la API** (el login es otra columna, `password_last_used`). Solo guarda el **último** uso, pero basta para responder *si hubo uso* después de la fecha de publicación.

**Lección.** Contener = **desactivar**. Detectar = credential report (rápido) y CloudTrail (detalle).

---

## Caso 7 · Ordering: IAM Identity Center con un IdP externo

**Escenario.** Conectar IAM Identity Center a un IdP externo. Hay que **elegir y ordenar 3 pasos** de una lista de 6.

**Necesidad.** Federación SAML funcional.

**Elementos del problema**
- Identity Center actúa como proveedor de servicio (SP).
- El IdP externo es la fuente de identidad.
- La metadata SAML establece la confianza.
- SCIM (opcional) aprovisiona usuarios y grupos.

**Restricciones**
- Solo 3 pasos, en orden, cada uno una vez como máximo.

**Análisis de la lista**
- **Configurar el IdP externo como fuente de identidad en Identity Center** ✅ → **paso 3**. Requiere la metadata del IdP.
- **Obtener la metadata SAML de Identity Center** ✅ → **paso 1**. Se carga en el IdP al registrar la app de AWS.
- **Obtener la metadata SAML del IdP externo** ✅ → **paso 2**. El IdP la genera después de registrar Identity Center.
- **Crear un rol IAM con trust policy hacia el "endpoint de API del IdP"** ❌ — Pertenece a la federación SAML directa con IAM (y referenciaría el ARN del proveedor SAML, no un endpoint). Identity Center crea los roles a partir de los permission sets.
- **Habilitar el aprovisionamiento automático en Identity Center** ❌ — SCIM es útil pero **opcional**, y por sí solo no sirve.
- **Habilitar el aprovisionamiento automático en el IdP** ❌ — Es la otra mitad de SCIM; con 3 espacios no caben las dos mitades junto con el intercambio de metadata, que sí es obligatorio.

**Lección.** Primero el **intercambio de metadata**, luego la **configuración**, y SCIM al final si hay espacio. La versión de la comunidad (empezar por la metadata del IdP e incluir SCIM) no coincide con la documentación.

---

## Caso 8 · Ordering: Security Hub custom action para aislar EC2

**Escenario.** Hay una Lambda que aísla instancias. Se quiere que el analista, desde Security Hub, pueda dispararla sobre hallazgos de EC2. Hay que ordenar 3 pasos.

**Necesidad.** Conectar Security Hub → EventBridge → Lambda.

**Elementos del problema**
- Custom action (genera un ARN).
- Regla de EventBridge (su event pattern necesita ese ARN).
- Selección de la action sobre los hallazgos.

**Restricciones**
- No se puede usar ni conectar algo que todavía no existe.

**Análisis**
- **Crear y aplicar un filter set a la regla de EventBridge en Security Hub** ❌ — No existe: los filter sets solo filtran la vista de la consola.
- **Crear una custom action en Security Hub** ✅ → **paso 1**.
- **Definir la regla en EventBridge** (pattern con el ARN de la custom action → Lambda) ✅ → **paso 2**.
- **Seleccionar la custom action sobre los hallazgos de EC2** ✅ → **paso 3**.

**Lección.** **Crear → conectar → usar.** Algunos bancos dan como "oficial" un orden que no coincide con cómo funcionan las custom actions.

---

## Caso 9 · Lambda no puede leer objetos de S3

**Escenario.** Una bucket policy permite `s3:GetObject` al principal `lambda.amazonaws.com` con condición `aws:SourceArn` de la función, pero con `Resource` igual al **ARN del bucket**. La función falla al leer.

**Necesidad.** Corregir la política para que la función lea los objetos.

**Elementos del problema**
- Principal de servicio.
- Acción a nivel de objeto.
- Recurso a nivel de bucket (**el error**).
- Condición `aws:SourceArn`.

**Restricciones**
- Cambiar la política, manteniendo el mínimo privilegio.

**Análisis de opciones**
- **Quitar la condición y usar el ARN de la función como principal `AWS`** ❌ — Una función no es un principal IAM, y el recurso sigue mal.
- **Agregar `s3:GetObject*` y `s3:GetBucket*`** ❌ — Más permisos, mismo error de recurso.
- **Cambiar `Resource` a `arn:aws:s3:::bucket/*`** ✅ — La acción y el recurso por fin coinciden.
- **Recurso = ARN de la función y principal = `s3.amazonaws.com`** ❌ — Invierte la lógica; eso sería "S3 invoca Lambda" y va en la política de la función.

**Debate de la comunidad: "C es correcta pero no suficiente".** Tiene razón técnica. Lambda firma con su **rol de ejecución**, no como `lambda.amazonaws.com`.
- Misma cuenta: basta con la política IAM del rol.
- Entre cuentas: política IAM del rol + bucket policy con el **ARN del rol**.

**Lección.** En el examen se evalúa `bucket` vs `bucket/*`. En la vida real, el permiso va en el **rol de ejecución**.

---

## Caso 10 · 10 reglas de Config en cuentas actuales y futuras

**Escenario.** Organización en una región. `management-01` es la management account y `security-01` es **admin delegado de AWS Config** (con aggregator). Cada cuenta gestiona sus propias reglas. Hay que desplegar 10 reglas en cuentas actuales y futuras y **activar Config automáticamente** al crear cuentas. Se eligen dos opciones.

**Necesidad.** Reglas comunes en toda la org + Config activo en cuentas nuevas.

**Elementos del problema**
- Admin delegado **de Config** (no de StackSets).
- Management account.
- Cuentas futuras.
- Los conformance packs necesitan Config activo.

**Restricciones**
- Cada cuenta solo puede hacer lo que su rol permite.
- Buena práctica: minimizar el uso de la management account.

**Análisis de opciones**
- **Plantilla con las 10 reglas desplegada por StackSets desde security-01** ❌ — security-01 no es admin delegado de StackSets.
- **Conformance pack desde security-01** ✅ — Los organization conformance packs se despliegan desde la management account **o el admin delegado de Config**, y se aplican a cuentas nuevas.
- **Conformance pack desde management-01** ❌ — Funcionaría, pero existe un admin delegado creado justamente para esto.
- **Plantilla que activa Config por StackSets desde security-01** ❌ — Mismo problema de permisos de StackSets.
- **Plantilla que activa Config por StackSets desde management-01** ✅ — StackSets service-managed con despliegue automático crea el recorder y el delivery channel en cada cuenta nueva.

**Lección.** Fíjate **de qué servicio** es admin delegado cada cuenta.

---

## Caso 11 · Token cifrado para Lambda al menor costo

**Escenario.** API Gateway invoca una Lambda que necesita un **token de un SaaS**. Hay que cifrarlo en reposo y entregarlo a la función en tiempo de ejecución, **lo más barato posible**.

**Necesidad.** Almacenamiento cifrado + lectura en runtime al mínimo costo.

**Elementos del problema**
- Un único secreto.
- Sin requisito de rotación.
- Prioridad: costo.

**Restricciones**
- "MOST cost-effectively".

**Análisis de opciones**
- **Secrets Manager + SDK** ❌ — Funciona, pero cobra por secreto y por llamadas; no se pidió rotación. *Fue la elección inicial del equipo.*
- **Lambda authorizer en API Gateway** ❌ — Autoriza llamadas a la API; no almacena ni cifra un token.
- **Parameter Store SecureString + SDK** ✅ — Cifrado con KMS y sin costo por parámetro en el nivel estándar.
- **Cifrar con KMS y pasarlo por variable de entorno** ❌ — Implica gestionar el cifrado a mano y el token queda en la configuración de la función; no es el patrón recomendado.

**Lección.** Sin rotación y con foco en costo → **Parameter Store**.

---

## Caso 12 · Permisos dinámicos para incidentes simultáneos

**Escenario.** Un equipo de respuesta usa **credenciales temporales de STS** con un rol entre cuentas. Cada miembro puede atender **varios tipos de incidentes a la vez**, y se quieren permisos **mínimos y dinámicos** según el incidente.

**Necesidad.** Permisos distintos **por sesión**.

**Elementos del problema**
- Rol entre cuentas.
- Sesiones simultáneas.
- Tipos de incidente distintos.

**Restricciones**
- El mecanismo debe ser por sesión, no por rol.

**Análisis de opciones**
- **Política del rol con todos los permisos posibles + session policy por incidente** ✅ — El permiso efectivo es la **intersección**; cada `AssumeRole` lleva su propia session policy, así que una persona puede tener varias sesiones con permisos distintos al mismo tiempo.
- **Política amplia + permissions boundary** ❌ — El boundary es **fijo** para el rol: cambiarlo afecta a todas las sesiones.
- **Rol sin permisos + session policy con lo necesario** ❌ — Las session policies **no conceden**: intersección con nada = nada.
- **Lambda por incidente que crea un rol temporal con una política administrada + boundary** ❌ — Complejo, crea roles al vuelo y no cumple el requisito de forma simple.

**Lección.** Session policy y boundary **solo recortan**. La session policy es **por sesión**; el boundary, **por entidad**.

---

## Caso 13 · La AMI forense arranca y se termina

**Escenario.** EC2 Image Builder crea una AMI endurecida, cifrada con una **clave KMS**. El equipo entra con un **rol federado** de la misma cuenta, lanza la AMI, y la instancia **arranca y se termina de inmediato**.

**Necesidad.** Lograr que la instancia inicie.

**Elementos del problema**
- AMI con snapshots cifrados.
- Rol federado distinto del rol de servicio de Image Builder.
- `RunInstances` sí funciona (la instancia llega a existir).

**Restricciones**
- Misma cuenta, así que no es un problema de compartir la AMI.

**Por qué ocurre.** EBS crea el volumen desde el snapshot cifrado y llama a KMS **en nombre de quien lanzó la instancia**. Si ese rol no puede usar la clave, el volumen raíz no se descifra y la instancia pasa a `terminated` (`Client.InternalError`). Image Builder funcionó porque usa **su propio rol**.

**Análisis de opciones**
- **Permitir `ec2:DescribeImages`** ❌ — Solo permite ver AMIs.
- **Permitir `ec2:StartInstances`** ❌ — Es para iniciar instancias detenidas; lanzar usa `RunInstances`, que ya funciona.
- **Key policy con `kms:Encrypt` y `kms:Decrypt` para el rol federado** ✅ — Ataca la causa. En la práctica también conviene `kms:CreateGrant`, `GenerateDataKeyWithoutPlaintext` y `ReEncrypt*`.
- **Permitir `kms:DescribeKey`** ❌ — Lee metadatos; no permite usar la clave.

**Lección.** "Arranca y se termina" = **permisos KMS** del volumen.

---

## Caso 14 · La clave KMS del atacante sigue usable

**Escenario.** Tras contener un ataque en varias regiones, queda una clave KMS del atacante con key policy `kms:*`. Se programó su eliminación ayer y **sigue habilitada**. Su ID empieza con **`mrk-`**. Hay que eliminarla lo antes posible.

**Necesidad.** Entender por qué sigue viva y eliminarla rápido.

**Elementos del problema**
- `mrk-` = clave **multirregión**.
- Ataque en varias regiones.
- La key policy ya permite todo.

**Restricciones**
- La espera mínima de eliminación es de **7 días** (máximo 30).

**Análisis de opciones**
- **Entrar como root y repetir la eliminación con 7 días** ❌ — No es un problema de permisos.
- **Buscar las regiones donde está el ID y programar la eliminación de las réplicas en 7 días** ✅ — La primaria queda en `PendingReplicaDeletion` hasta que se eliminan sus réplicas, que siguen activas. `describe-key` muestra `MultiRegionConfiguration`.
- **Dar `kms:*` al principal y repetir la eliminación** ❌ — Mismo error de diagnóstico.
- **Deshabilitar la clave y pedir la eliminación en 30 días** ❌ — 30 es el máximo, y deshabilitar la primaria no deshabilita las réplicas.

**Lección.** Lee el ID: **`mrk-`** cambia la respuesta.

---

## Caso 15 · Que las instancias solo reciban tráfico de CloudFront

**Escenario.** Tras un DDoS se puso CloudFront delante de un **ALB público**, pero sigue llegando tráfico directo al ALB. Se eligen dos pasos.

**Necesidad.** Que el ALB distinga lo que viene de CloudFront y rechace lo demás.

**Elementos del problema**
- ALB con DNS público.
- CloudFront como única puerta deseada.
- No hay mecanismo de verificación.

**Restricciones**
- Dos opciones complementarias.
- El filtro se aplica en el ALB.

**Análisis de opciones**
- **Cache key policy para permitir un header personalizado** ❌ — Las cache policies deciden qué entra en la clave de caché; no agregan headers al origen.
- **CloudFront agrega un header personalizado (secreto) a las peticiones al origen** ✅
- **El ALB solo reenvía peticiones que traen ese header** ✅ — Con una regla de listener; el resto recibe, por ejemplo, un 403.
- **Usar `X-Forwarded-For` para revisar la IP del cliente** ❌ — Indica la IP del cliente, no prueba que la petición pasó por tu distribución, y se puede falsificar.
- **Mismo certificado X.509 de ACM en ambos** ❌ — Cifra el tránsito; no autentica el origen de la petición.

**Repregunta del equipo: ¿y si permito en el SG del ALB solo el "SG de CloudFront"?**
- **No existe** un SG de CloudFront.
- Lo que sí existe es la prefix list administrada `com.amazonaws.global.cloudfront.origin-facing`, pero permite a **todo** CloudFront, incluida la distribución de un atacante apuntando a tu ALB. Por eso se combina con el header.
- **VPC Origins** (ALB interno) elimina el problema de raíz.

**Lección.** Header secreto = "viene de **mi** distribución". Prefix list = "viene de CloudFront".

---

## Caso 16 · Etiqueta CostCenter obligatoria con 3 valores

**Escenario.** En una organización, todos los recursos deben tener la etiqueta `CostCenter` con uno de **tres valores** aprobados, y debe impedirse cambiarla a un valor no aprobado.

**Necesidad.** Presencia obligatoria + valores válidos + protección contra cambios, de forma preventiva.

**Elementos del problema**
- Tag policies de Organizations.
- SCP.
- Recursos nuevos y existentes.

**Restricciones**
- Debe **impedir**, no solo reportar.

**Análisis de opciones**
- **Regla de Config con Guard + SCP que niega si `aws:RequestTag/CostCenter` no es uno de los 3 valores** ❌ — Config es detectivo, y la combinación no protege los cambios posteriores de la etiqueta de forma consistente.
- **CloudTrail + EventBridge + Lambda que "bloquea" la creación** ❌ — Cuando la Lambda corre, el recurso ya existe: solo puede remediar.
- **Tag policy con enforcement + SCP que niega la creación si `aws:RequestTag/CostCenter` es nulo** ✅ — La tag policy con `enforced_for` bloquea valores no permitidos (al crear y al cambiar); la SCP con `Null` exige que la etiqueta exista.
- **Tag policy sin enforcement + EventBridge/Lambda** ❌ — Sin `enforced_for` la tag policy solo reporta, y la Lambda llega tarde.

**Modos de las tag policies**

| Modo | Campo | Efecto |
|---|---|---|
| Reporte (por defecto) | `tag_key` + `tag_value` | Solo informa |
| Enforcement | `enforced_for` | Bloquea valores no permitidos; **no** exige presencia |
| Required tags para IaC | `report_required_tag_for` | Valida CloudFormation, Terraform y Pulumi |

**Lección.** Valor válido → **tag policy con enforcement**. Presencia → **SCP `Null`**.

---

## Caso 17 · EC2 pierde acceso a una clave KMS aunque IAM está bien

**Escenario.** En una cuenta miembro, una aplicación en EC2 usa una CMK (key policy por defecto, rotación automática) mediante su instance profile. De pronto pierde el acceso, aunque la política IAM del rol es correcta. Se eligen **dos** causas.

**Necesidad.** Explicar la pérdida de acceso con IAM correcto.

**Elementos del problema**
- SCP de Organizations.
- Key policy (fuente principal de autorización en KMS).
- Política IAM (solo cuenta si la key policy la habilita).
- Rotación automática.

**Restricciones**
- Un Deny explícito en cualquier capa gana.

**Análisis de opciones**
- **"Organizations aplicó una política IAM a la cuenta"** ❌ — Organizations aplica SCP, no políticas IAM a cuentas.
- **AWS rotó la clave automáticamente** ❌ — La rotación conserva el ID y el material anterior para descifrar; no rompe el acceso.
- **Una SCP en la OU deniega las llamadas a KMS** ✅ — La SCP es el techo de la cuenta.
- **La key policy cambió y ya no habilita las políticas IAM** ✅ — Sin el statement de la cuenta (`arn:aws:iam::<cuenta>:root`), las políticas IAM no tienen efecto sobre la clave.
- **La key policy permite `kms:RevokeGrant` al administrador** ❌ — Agregar un permiso de administración no quita acceso a nadie.

**Lección.** Para KMS: **SCP → key policy → IAM → grants**. IAM correcto no basta.

---

[⬅️ Volver al índice](../README.md)
