# 🛡️ Equipo Amber · Guía de estudio AWS Certified Security – Specialty (SCS-C03)

Repositorio **privado** del equipo **Amber** para preparar en conjunto el examen **AWS Certified Security – Specialty (SCS-C03)**, la versión vigente desde el 2 de diciembre de 2025.

Reúne:

- **La guía oficial del examen** explicada en español, con un archivo por dominio.
- **Escenarios de práctica** con solución, porqué y trampa típica.
- **17 casos difíciles** analizados opción por opción, con los debates y las correcciones que salieron durante la preparación.
- **Material de referencia**: conceptos profundos, palabras gatillo, trampas recurrentes y servicios en alcance.

> 🔒 **Uso interno.** Este repositorio es solo para el equipo Amber.
> - No contiene preguntas reales del examen: los escenarios están redactados con nuestras palabras.
> - No copies los casos a sitios públicos ni agregues contenido de "dumps": compartir contenido del examen viola el acuerdo del programa de certificación de AWS.
> - Ante cualquier duda técnica, manda la **documentación oficial** ([recursos](referencia/recursos-oficiales.md)).

---

## 📂 Estructura del repositorio

```
.
├── README.md                     ← estás aquí
├── dominios/
│   ├── 01-detection.md                          (16 %)
│   ├── 02-incident-response.md                  (14 %)
│   ├── 03-infrastructure-security.md            (18 %)
│   ├── 04-identity-and-access-management.md     (20 %)
│   ├── 05-data-protection.md                    (18 %)
│   └── 06-security-foundations-and-governance.md (14 %)
├── casos-hard/
│   └── README.md                 ← 17 casos difíciles con análisis completo
└── referencia/
    ├── el-examen.md              ← formato, perfil, pesos, cambios C02 → C03
    ├── conceptos-profundos.md
    ├── palabras-gatillo.md
    ├── trampas-recurrentes.md
    ├── servicios-en-alcance.md
    └── recursos-oficiales.md
```

## 🗺️ Por dónde empezar

| Si quieres… | Ve a… |
|---|---|
| Entender el examen (formato, pesos, novedades) | [referencia/el-examen.md](referencia/el-examen.md) |
| Estudiar un dominio | [dominios/](dominios/) |
| Practicar con los casos más difíciles | [casos-hard/README.md](casos-hard/README.md) |
| Repasar la noche anterior | [palabras-gatillo](referencia/palabras-gatillo.md) + [trampas](referencia/trampas-recurrentes.md) |
| Entender el "por qué" de fondo | [conceptos-profundos](referencia/conceptos-profundos.md) |

## 📊 Dominios del examen

| # | Dominio | Peso | Archivo | Novedades C03 |
|---|---|---|---|---|
| 1 | Detection | 16 % | [01-detection.md](dominios/01-detection.md) | Security Lake, Route 53 Resolver logs |
| 2 | Incident Response | 14 % | [02-incident-response.md](dominios/02-incident-response.md) | Validar hallazgos, FIS, Resilience Hub |
| 3 | Infrastructure Security | 18 % | [03-infrastructure-security.md](dominios/03-infrastructure-security.md) | **IA generativa (OWASP LLM)**, OCSF, Verified Access |
| 4 | **Identity and Access Management** | **20 %** | [04-identity-and-access-management.md](dominios/04-identity-and-access-management.md) | Verified Permissions, Roles Anywhere |
| 5 | Data Protection | 18 % | [05-data-protection.md](dominios/05-data-protection.md) | Material importado vs AWS, enmascarado, Private CA |
| 6 | Security Foundations and Governance | 14 % | [06-security-foundations-and-governance.md](dominios/06-security-foundations-and-governance.md) | RCP, declarative policies, root centralizado |

**Datos rápidos:** 50 preguntas puntuadas + 15 sin puntuar · 750/1000 para aprobar · puntuación compensatoria · sin penalización por error · tipos: opción múltiple, respuesta múltiple, **ordering** y **matching**.

---

## 🧠 Método de estudio del equipo

Para cada pregunta de práctica, responde en este orden (es el formato que usan los [casos difíciles](casos-hard/README.md)):

1. **Escenario**: explica con tus palabras qué está pasando.
2. **Necesidad**: qué hay que lograr realmente.
3. **Elementos del problema**: lista breve de servicios, cuentas y datos.
4. **Restricciones**: *least overhead*, *most cost-effective*, *no manual effort*, *temporary credentials*, *across the organization*…
5. **Opciones en orden (A → última)**: cada una con ✅ o ❌ y **por qué** es o no la adecuada.
6. **Lección**: una regla corta para recordar.

### Plantilla

```markdown
## Escenario
...
## Necesidad
...
## Elementos del problema
- ...
## Restricciones
- ...
## Análisis de opciones
- **A.** ... ✅/❌ — porque ...
- **B.** ... ✅/❌ — porque ...
## Lección
...
```

---

## 📅 Plan de estudio

### Prioridad según el peso y las novedades

1. **IAM (20 %)**: evaluación de políticas, cross-account, Identity Center, Access Analyzer, ABAC.
2. **Novedades C03**: GenAI/Bedrock Guardrails, OCSF/Security Lake, enmascarar datos, material importado vs generado, Private CA, root centralizado, RCP, declarative policies.
3. **Data Protection e Infra (18 % cada uno)**: KMS a fondo, WAF/Shield/CloudFront, SG vs NACL.

### Plan de 2 semanas

| Día | Foco | Actividad |
|---|---|---|
| 1 | Guía oficial | Leer el índice y [el-examen.md](referencia/el-examen.md) y marcar lo que no dominas |
| 2–3 | IAM | Evaluación de políticas, SCP/RCP, boundaries y session policies, Identity Center, Roles Anywhere, Verified Permissions, Access Analyzer |
| 4–5 | Data Protection | KMS (tipos, key policy, multirregión, importado, XKS), CloudHSM, Secrets Manager, Object Lock, Backup Vault Lock, Private CA, enmascarado |
| 6–7 | Infrastructure | WAF, Shield, CloudFront, Network Firewall, DNS Firewall, Verified Access, híbrido (DX, VPN, MACsec), Inspector, Session Manager, **Bedrock Guardrails** |
| 8 | Detection | GuardDuty (todas sus protecciones), Security Hub, Security Lake, CloudTrail (org, data events, Lake), destinos de logs |
| 9 | Incident Response | Revocar sesiones, aislamiento, evidencia forense, automatización con EventBridge, FIS, Resilience Hub, ARC |
| 10 | Governance | Organizations (todas las políticas), Control Tower, Config, Firewall Manager, Service Catalog, Audit Manager, Artifact |
| 11 | Repaso | [casos-hard](casos-hard/README.md) + [referencia](referencia/) |
| 12 | Simulacro 1 | 65 preguntas en 170 min. Anota los aciertos **por dominio** |
| 13 | Refuerzo | Repasar los 2 dominios más débiles en la documentación |
| 14 | Simulacro 2 | Repetir y confirmar el ritmo (~2,5 min por pregunta) |

### Consejos para el día del examen

- Lee **primero la última frase** (qué te piden) y luego busca las **restricciones**: *least overhead*, *most cost-effective*, *no manual effort*, *temporary credentials*, *across the organization*.
- Descarta primero las opciones **imposibles**, luego las que **no cumplen una restricción**, y elige entre las que quedan la **más nativa**.
- En respuesta múltiple, las correctas suelen ser **complementarias**, no redundantes.
- Marca las preguntas dudosas y vuelve al final: **nunca dejes nada en blanco**.


---

## 🤝 Cómo colaborar en el equipo

- **Nuevos casos:** agrégalos en `casos-hard/` con la plantilla de arriba, redactados con tus palabras (sin copiar enunciados de bancos de preguntas).
- **Correcciones:** abre un *issue* o un *pull request* con el enlace a la documentación oficial que lo respalda.
- **Desacuerdos:** si la "respuesta oficial" de un banco contradice la documentación, documenta ambas posturas y la fuente; así se resolvieron varios de los casos difíciles.
- **Términos:** explicación en español, nombres de servicios y términos del examen en inglés.

---

<sub>Material interno y no oficial del equipo Amber. AWS y sus nombres de servicio son marcas de Amazon.com, Inc. o sus filiales. La estructura de dominios, tareas y habilidades proviene de la guía oficial del examen SCS-C03, resumida y explicada en español. Última revisión: diciembre de 2026.</sub>
