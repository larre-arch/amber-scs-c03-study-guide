# Palabras gatillo

| Si el enunciado dice… | Piensa en… |
|---|---|
| detectar amenazas / actividad maliciosa | GuardDuty |
| datos sensibles / PII en S3 | Macie (muchos buckets → automated discovery) |
| CVE / vulnerabilidades | Inspector (imágenes → ECR enhanced scanning) |
| investigar / causa raíz | Detective |
| quién hizo qué | CloudTrail (objetos → data events) |
| consultar eventos con SQL sin montar Athena | CloudTrail Lake |
| data lake de seguridad / OCSF | Security Lake |
| estado de configuración / compliance | AWS Config |
| centralizar hallazgos | Security Hub + admin delegado |
| DDoS | Shield Advanced + WAF |
| DDoS L7 "no manual effort" | Automatic application layer DDoS mitigation |
| muchas IPs, sin afectar a legítimos | WAF rate-based |
| solo tráfico desde CloudFront | Header secreto / prefix list / VPC Origins |
| empleados / acceso centralizado | IAM Identity Center |
| usuarios de mi app | Cognito |
| cargas on-prem sin access keys | IAM Roles Anywhere |
| autorización fina dentro de la app | Verified Permissions |
| toda la organización / denegar | SCP |
| principales externos sobre mis recursos | RCP |
| máximo que un desarrollador puede otorgar | Permissions boundary |
| permisos dinámicos por sesión | Session policy |
| proveedor externo asume mi rol | `sts:ExternalId` |
| rotación de credenciales | Secrets Manager |
| lo más barato sin rotación | Parameter Store SecureString |
| compartir recurso entre cuentas | RAM (o Service Catalog para productos aprobados) |
| WORM / inmutable / ransomware | Object Lock (compliance) / Backup Vault Lock |
| enmascarar PII en logs | CloudWatch Logs data protection policy |
| sin VPN, zero trust | Verified Access |
| acceso a instancias sin puertos abiertos | Session Manager |
| `mrk-` | Clave KMS multirregión |
| material expiró o se borró | Reimportar el mismo material |
| la instancia "arranca y se termina" | Permisos KMS del volumen |
| bloquear antes de desplegar (IaC) | CloudFormation Guard / Control Tower proactive controls (Hooks) |
| least effort / least overhead | Servicio nativo, sin código propio |


---

[⬅️ Volver al índice](../README.md)
