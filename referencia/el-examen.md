# El examen SCS-C03: datos, perfil, dominios y cambios

## 1. El examen en números

| Dato | Valor |
|---|---|
| Código | SCS-C03 (reemplazó a SCS-C02 el 2 de diciembre de 2025) |
| Preguntas puntuadas | **50** |
| Preguntas sin puntuar | **15** (no se identifican; se usan para evaluar preguntas futuras) |
| Resultado | Aprobado / no aprobado, con puntaje escalado de 100 a 1000 |
| Puntaje mínimo | **750** |
| Modelo de puntuación | **Compensatorio**: no hace falta aprobar cada dominio, solo el total |
| Penalización por error | **Ninguna**: las preguntas en blanco cuentan como incorrectas, así que responde siempre |
| Duración y precio | 170 minutos y 300 USD según fuentes públicas. Confírmalos en la página oficial antes de agendar |

### Tipos de pregunta

| Tipo | Cómo funciona | Consejo |
|---|---|---|
| **Opción múltiple** | 1 correcta y 3 distractores | Descarta primero lo técnicamente imposible |
| **Respuesta múltiple** | 2 o más correctas entre 5 o más opciones | Las correctas suelen **complementarse** (detectar + responder, red + aplicación) |
| **Ordering** | 3 a 5 respuestas que hay que elegir **y ordenar** | Piensa en dependencias: no puedes **usar** lo que no has **creado** |
| **Matching** | Emparejar respuestas con 3 a 7 enunciados | Cada respuesta suele usarse una sola vez: empieza por las parejas obvias |

> En **ordering** y **matching** hay que acertar **todo** para obtener el punto.

---

## 2. Perfil del candidato

La guía oficial describe a alguien con el **equivalente a 3–5 años** asegurando soluciones en la nube.

**Conocimientos recomendados:**

- Modelo de responsabilidad compartida y cómo se aplica.
- Gestión de identidades a escala.
- Gobierno multicuenta.
- Riesgos de la cadena de suministro de software.
- Estrategias de prevención y respuesta a incidentes.
- Gestión de vulnerabilidades en la nube.
- Reglas de firewall a escala, de la capa 3 a la 7.
- Análisis de causa raíz de incidentes.
- Experiencia respondiendo a una auditoría.
- Estrategias de logging y monitoreo.
- Cifrado en reposo y en tránsito.
- Controles de recuperación ante desastres y backups.

**Lo que el examen también valida:** tomar decisiones que equilibren **costo, seguridad y complejidad de despliegue**. Por eso abundan frases como *"LEAST operational overhead"*, *"MOST cost-effective"* o *"with no manual effort"*.

**Fuera del alcance** (no te lo van a pedir): diseñar algoritmos criptográficos, analizar tráfico a nivel de paquete, diseñar despliegues completos en la nube, administrar equipos de usuario final y entrenar modelos de machine learning.

---

## 3. Dominios y pesos

| # | Dominio | Peso | Tareas |
|---|---|---|---|
| 1 | Detection | 16 % | 1.1 Monitoreo y alertas · 1.2 Logging · 1.3 Troubleshooting |
| 2 | Incident Response | 14 % | 2.1 Plan de respuesta · 2.2 Responder a eventos |
| 3 | Infrastructure Security | 18 % | 3.1 Borde de red · 3.2 Cómputo · 3.3 Controles de red |
| 4 | **Identity and Access Management** | **20 %** | 4.1 Autenticación · 4.2 Autorización |
| 5 | Data Protection | 18 % | 5.1 En tránsito · 5.2 En reposo · 5.3 Secretos y claves |
| 6 | Security Foundations and Governance | 14 % | 6.1 Cuentas · 6.2 Despliegue seguro · 6.3 Cumplimiento |

Con 50 preguntas puntuadas, esto equivale aproximadamente a: IAM ~10 · Infra ~9 · Data ~9 · Detection ~8 · IR ~7 · Governance ~7.

---

## 4. Qué cambió de SCS-C02 a SCS-C03

### Reorganización de dominios

| SCS-C02 | SCS-C03 |
|---|---|
| D1 Threat Detection and Incident Response (14 %) | D1 **Detection** (16 %) |
| D2 Security Logging and Monitoring (18 %) | D2 **Incident Response** (14 %) |
| D3 Infrastructure Security (20 %) | D3 Infrastructure Security (18 %) |
| D4 Identity and Access Management (16 %) | D4 Identity and Access Management (**20 %**) |
| D5 Data Protection (18 %) | D5 Data Protection (18 %) |
| D6 Management and Security Governance (14 %) | D6 **Security Foundations and Governance** (14 %) |

Detección y logging se unificaron en el Dominio 1, la respuesta a incidentes quedó sola en el Dominio 2 e IAM pasó a ser el dominio de mayor peso.

### 🆕 Contenido nuevo (prioridad de estudio)

| Habilidad | Tema nuevo | Qué estudiar |
|---|---|---|
| 2.2.3 | Validar hallazgos para evaluar alcance e impacto | Leer hallazgos de GuardDuty, Security Hub, Inspector y Macie y decidir si son reales |
| 3.1.4 | Integraciones del borde con terceros, formato **OCSF** y reglas WAF de terceros | Security Lake (OCSF), reglas administradas de WAF del Marketplace |
| 3.2.7 | **Protecciones para aplicaciones de IA generativa** (OWASP Top 10 para LLM) | Amazon Bedrock Guardrails, IAM y red para Bedrock (ver [sección 5.3](../dominios/03-infrastructure-security.md)) |
| 5.1.3 | **Cifrado en tránsito entre recursos** | EMR, EKS, SageMaker AI (tráfico entre nodos) y cifrado Nitro |
| 5.3.3 | **Material de clave importado vs generado por AWS** | Diferencias en rotación, expiración, borrado y durabilidad |
| 5.3.4 | **Enmascarar datos sensibles** | Data protection policies de CloudWatch Logs y de mensajes SNS |
| 5.3.5 | Claves y certificados en una o varias regiones | Claves KMS multirregión y AWS Private CA |

### ❌ Contenido eliminado

- AWS Security Finding Format (**ASFF**) como tema explícito.
- La *AWS Security Incident Response Guide* como tema explícito.
- Seguridad basada en host (firewalls de host, hardening a mano).
- Conceptos básicos de TCP/IP, el modelo OSI y utilidades de red.
- Análisis de alcanzabilidad con VPC Reachability Analyzer.
- Componentes básicos de una política (Principal, Action, Resource, Condition) como tema aislado. **Igual tienes que saber leer políticas.**
- Conceptos de TLS como tema aislado y VIF públicas o privadas entre regiones.
- Hosting de sitios estáticos en S3.
- Encontrar brechas de seguridad con revisiones de arquitectura y análisis de costos.

> 💡 Que algo se haya eliminado como tema **no significa** que no aparezca como parte de un escenario. Por ejemplo, las NACL y los puertos efímeros siguen siendo clave para resolver preguntas de controles de red (3.3.1).


---

[⬅️ Volver al índice](../README.md)
