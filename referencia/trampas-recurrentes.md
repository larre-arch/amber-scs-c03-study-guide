# Trampas recurrentes

1. **Detectar ≠ mitigar ≠ notificar.** Si piden mitigar, descarta lo que solo alerta. Si piden automatizar, descarta lo que solo envía un correo.
2. **Los security groups solo permiten:** no hay deny, ni filtro por país, ni capa 7.
3. **Las SCP no leen contenido** (puertos, CIDR) y **no gobiernan principales externos**.
4. **Términos de un servicio puestos en otro:** "identity pool en Identity Center", "AWS managed application en Cognito", "SG de CloudFront", "regla geográfica en un SG".
5. **Opciones técnicamente imposibles:** usar una clave KMS en otra región, exportar una clave, adjuntar una política IAM a un usuario de otra cuenta, que un servicio "invoque Lambda directamente" cuando no puede.
6. **`bucket` ≠ `bucket/*`**: las acciones de objeto necesitan el ARN de los objetos.
7. **Lambda o EventBridge "bloquean"**: en realidad reaccionan **después** de que el cambio ocurrió (remedian, no previenen).
8. **CloudTrail = plano de control**: no ve tráfico web, logs de WAF ni el contenido de las peticiones.
9. **"Funciona, pero no es lo mejor":** usar la management account cuando hay admin delegado; crear un trail nuevo en vez de modificar el existente.
10. **Distractores frecuentes:** Cloud Map, App Mesh, Trusted Advisor y Audit Manager usados fuera de su propósito.
11. **Votos de la comunidad:** en bancos de práctica, la respuesta "más votada" se equivoca con frecuencia. **Manda la documentación.**


---

[⬅️ Volver al índice](../README.md)
