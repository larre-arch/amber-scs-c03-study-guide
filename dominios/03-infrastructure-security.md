# Dominio 3 · Infrastructure Security (18 %)

## Tarea 3.1 · Controles en el borde de la red

| Habilidad | En español | Servicios clave |
|---|---|---|
| 3.1.1 | Estrategia de borde según las amenazas esperadas | — |
| 3.1.2 | Protección del borde | Cabeceras de CloudFront, **WAF**, políticas de **IoT**, OWASP Top 10, **CORS** en S3, Shield Advanced |
| 3.1.3 | Reglas según requisitos | Geografía, geolocalización, **rate limiting**, *client fingerprinting* (JA3/JA4) |
| 3.1.4 🆕 | Integración con servicios del borde y de terceros | Ingesta en **OCSF**, reglas WAF de terceros |

## Tarea 3.2 · Controles para cómputo

| Habilidad | En español | Servicios clave |
|---|---|---|
| 3.2.1 | AMIs e imágenes de contenedor endurecidas | **EC2 Image Builder**, Systems Manager |
| 3.2.2 | Usar correctamente instance profiles, service roles y execution roles | IAM |
| 3.2.3 | Escanear vulnerabilidades y vigilar el runtime | **Inspector** (ECR, Lambda), **GuardDuty Runtime Monitoring** |
| 3.2.4 | Parches automatizados con validación continua | **SSM Patch Manager**, Inspector |
| 3.2.5 | Acceso administrativo seguro | **Session Manager**, **EC2 Instance Connect** |
| 3.2.6 | Seguridad en el pipeline | **Amazon Q Developer**, CodeGuru Security |
| 3.2.7 🆕 | **Guardrails para IA generativa** | OWASP Top 10 para LLM, **Bedrock Guardrails** |

## Tarea 3.3 · Controles de red

| Habilidad | En español | Servicios clave |
|---|---|---|
| 3.3.1 | Permitir o bloquear tráfico | Security groups, NACL, **Network Firewall** |
| 3.3.2 | Conectividad híbrida y multicloud segura | Site-to-Site VPN, Direct Connect, **MACsec** |
| 3.3.3 | Requisitos de comunicación entre on-prem y AWS | **AWS Verified Access** |
| 3.3.4 | Segmentación de red | Tráfico norte/sur y este/oeste, subredes aisladas |
| 3.3.5 | Detectar accesos de red innecesarios | Verified Access, **Network Access Analyzer**, Inspector (alcanzabilidad) |

## ✅ Qué saber

**Borde: CloudFront, WAF y Shield**

| Necesidad | Solución |
|---|---|
| DDoS capas 3/4 | Shield Standard (gratis); **Shield Advanced** suma SRT, protección de costos y métricas |
| DDoS capa 7 automático | Shield Advanced + **automatic application layer DDoS mitigation** (crea y retira reglas WAF solo) |
| Muchas IPs sin afectar a los legítimos | WAF **rate-based rule** |
| Bloquear un patrón (User-Agent, header, URI) | Regla personalizada de WAF que **bloquea** ese patrón |
| SQLi, XSS, bots | Managed rules (Core, SQL database, **Bot Control**) |
| Aplicar WAF en muchas cuentas, incluidos recursos futuros | **Firewall Manager** |
| Bloquear países (licencias) | **Geo restriction de CloudFront** o geo match de WAF |
| Que el origen solo acepte tráfico de **tu** CloudFront | Header secreto (CloudFront lo agrega y el ALB lo exige) + prefix list `com.amazonaws.global.cloudfront.origin-facing` en el SG; o **VPC Origins** (ALB interno) |
| S3 solo accesible vía CloudFront | **OAC** (Origin Access Control) en la bucket policy |
| Cabeceras de seguridad sin tocar código | Response headers policy (por ejemplo, `SecurityHeadersPolicy`), CloudFront Functions o Lambda@Edge |

- Los **security groups** no tienen deny, geo ni capa 7. Para bloquear, usa WAF, NACL o Network Firewall.
- **Cognito**: no tiene restricción geográfica nativa. Para validar el registro, usa el **Lambda trigger pre sign-up**; para filtrar países, **WAF** asociado al user pool.

**Cómputo**

- **Roles correctos:** instance profile (EC2) · **task role** (cada tarea ECS; el *execution role* es para que ECS descargue imágenes y secretos) · execution role (Lambda) · service role (para que un servicio actúe en tu nombre).
- **IMDSv2** obligatorio reduce el robo de credenciales por SSRF.
- **Session Manager:** sin puertos abiertos, sin bastion, con auditoría. Requiere SSM Agent + `AmazonSSMManagedInstanceCore`.
- **EC2 Instance Connect:** clave pública temporal (~60 s). Si se rotan las **host keys**, hay que subirlas a la base de *trusted host keys* de AWS.
- **ECR:** el cifrado KMS se define **al crear** el repositorio, así que para cambiarlo hay que recrearlo. Escaneo básico o mejorado (con Inspector).
- **Inspector:** EC2 (con agente SSM o sin agente), imágenes ECR y Lambda (estándar y de código).
- **GuardDuty Runtime Monitoring:** EKS, ECS (incluido Fargate) y EC2 a nivel de sistema operativo.

**🤖 IA generativa (nuevo: 3.2.7)**

OWASP Top 10 para aplicaciones LLM (edición 2025) y cómo se mitiga en AWS:

| Riesgo OWASP LLM | Mitigación en AWS |
|---|---|
| LLM01 Prompt injection | Bedrock Guardrails (*prompt attack filter*), validación de entradas |
| LLM02 Divulgación de información sensible | Guardrails (*sensitive information filters*: bloquear o enmascarar PII), Macie en los datos de origen |
| LLM03 Cadena de suministro | Modelos de proveedores confiables, control de acceso a modelos con IAM, Inspector y escaneo de dependencias |
| LLM04 Envenenamiento de datos o del modelo | Control de acceso e integridad de los datos de entrenamiento y RAG (S3 con versionado y Object Lock) |
| LLM05 Manejo inseguro de la salida | Validar y sanitizar la salida antes de usarla (WAF/OWASP en la app) |
| LLM06 Agencia excesiva | **Mínimo privilegio** para los roles de Bedrock Agents y sus action groups; confirmación humana |
| LLM07 Filtración del system prompt | No guardar secretos en prompts; Guardrails |
| LLM08 Debilidades en vectores y embeddings | Control de acceso a la base de conocimiento, cifrado KMS, aislamiento por cliente |
| LLM09 Desinformación | *Contextual grounding checks* y *automated reasoning checks* de Guardrails |
| LLM10 Consumo sin límite | Cuotas, rate limiting (WAF, API Gateway), monitoreo de costos |

Controles base de Bedrock: IAM para acceso a modelos · VPC endpoint (**PrivateLink**) · cifrado KMS · CloudTrail + *model invocation logging* · Guardrails (filtros de contenido, temas denegados, filtros de palabras, PII, grounding).

**Red**

| | Security Group | Network ACL |
|---|---|---|
| Estado | **Stateful** | **Stateless** |
| Reglas | Solo allow | Allow y deny |
| Nivel | Interfaz (instancia) | Subred |
| Evaluación | Todas las reglas | La primera que coincide (número menor) |
| Respuestas | Automáticas | Necesitan puertos efímeros (**1024–65535**) |

- **Capas típicas:** ALB desde `0.0.0.0/0` → web solo desde **sg-ALB** → DB solo desde **sg-Web** (+ bastion) → SSH al bastion solo desde la IP corporativa. El ALB **nunca** habla con la DB.
- **Network Firewall:** inspección stateful/stateless con reglas compatibles con Suricata y filtrado de dominios; solo ve el tráfico **enrutado por él**.
- **Route 53 Resolver DNS Firewall:** bloquea consultas a dominios maliciosos.
- **Híbrido:**
  - Direct Connect **no cifra**: para IPsec, **VPN sobre DX**.
  - **MACsec** cifra en capa 2 en conexiones dedicadas.
  - Para baja latencia + IPsec, combina DX + VPN.
- **Verified Access:** acceso a aplicaciones corporativas **sin VPN**, con zero trust (identidad + estado del dispositivo).
- **VPC endpoints:**
  - **Gateway** (S3, DynamoDB): por tabla de rutas.
  - **Interface** (PrivateLink): para el resto.
  - Se limitan con **endpoint policies** y con `aws:SourceVpce` en las políticas de recursos.
- **Pentest en AWS:** sin aprobación previa en servicios permitidos (EC2, RDS, Lambda, etc.). **Prohibidos:** DoS o *flooding*, *zone walking* en Route 53 y fuerza bruta contra el espacio de nombres de S3.

## 🧪 Escenarios de práctica

| Escenario | Solución | Por qué | Trampa |
|---|---|---|---|
| Credential stuffing desde muchas IPs con un User-Agent conocido | WAF que **bloquea** ese User-Agent | Es el patrón común | Regla "allow legítimos"; SG con deny |
| Un DDoS tumbó un ecommerce; minimizar downtime | Shield Advanced + WAF | L3/L4 + L7 + SRT | GuardDuty (no bloquea) |
| DDoS de capa 7 en tiempo real, sin intervención humana | Rate-based + Shield Advanced + mitigación automática de capa de aplicación | Totalmente automático | Proactive engagement (son personas) |
| Tráfico malicioso de 2 países, app global | WAF rate-based | No afecta a los legítimos | Bloquear países enteros |
| Las instancias reciben tráfico que se salta CloudFront | Header secreto en CloudFront + el ALB lo exige | Prueba que viene de **tu** distribución | "SG de CloudFront" (no existe) |
| Cabeceras de seguridad + latencia global sin tocar código | CloudFront + Lambda@Edge (origin response) | CloudFront sirve EC2 y S3 | ALB (no tiene S3 como destino) |
| Imágenes vistas en países sin licencia | OAC + geo restriction de CloudFront | Cierra S3 y filtra países | Route 53 geolocation |
| Reglas de SG para 3 capas + bastion | Cada capa acepta a la anterior por SG; SSH desde la IP corporativa | Mínimo privilegio en red | Abrir la web a `0.0.0.0/0` |
| NACL: salida 443 y bloquear entrada 3306 | Deny 3306 (regla 100) → allow 1024-65535 (regla 200) de entrada; allow 443 de salida | Respuestas por puertos efímeros | Permitir 443 de entrada |
| WAF contra SQLi y bots en 12 cuentas, incluidos recursos futuros | Firewall Manager | Aplicación centralizada y automática | Config + remediación propia |
| Registros fraudulentos fuera de Francia en Cognito | Lambda pre sign-up + WAF con geo match | Validación + filtro | "Restricción geográfica de Cognito" |
| DB on-prem sensible a latencia que exige IPsec | Direct Connect + Site-to-Site VPN | Latencia estable + cifrado | DX solo |
| Pentest permitido | Escaneo de puertos en tu VPC + SQLi contra tu app | Política de AWS | Flooding o zone walking |
| Instance Connect falla tras rotar host keys | Subir las nuevas host keys a la base de AWS | Host key = identidad del servidor | Crear un nuevo key pair |
| Cifrar ECR con KMS + escanear CVE | Recrear repositorios con KMS + scanning | El cifrado se fija al crear | Trusted Advisor |
| Cifrado en tránsito y en reposo al menor costo | ACM en el ALB + TLS a RDS + RDS y EBS cifrados | Nativo y barato | CloudHSM o certificados de terceros |


---

[⬅️ Volver al índice](../README.md)
