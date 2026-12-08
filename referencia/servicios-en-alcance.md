# Servicios dentro y fuera del alcance

> La guía aclara que la seguridad afecta a **todos** los servicios: aunque un servicio no aparezca, sus aspectos de seguridad sí pueden preguntarse. Por ejemplo, no te preguntarán cómo replicar un bucket, pero sí cómo configurar su bucket policy.

## Dentro del alcance

| Categoría | Servicios |
|---|---|
| **Analytics** | Athena, OpenSearch Service |
| **Integración** | SNS, Step Functions |
| **Cómputo** | API Gateway, EC2 (incluye Image Builder e Instance Connect), EKS, EMR, Lambda, Data Lifecycle Manager |
| **Developer Tools** | Fault Injection Service |
| **IoT** | IoT Core |
| **Machine Learning** | **Bedrock**, CodeGuru Security, **Q Business**, **Q Developer**, SageMaker AI |
| **Gestión y gobierno** | CloudFormation, CloudTrail, **CloudTrail Lake**, CloudWatch, Config, **Control Tower**, Managed Grafana, Organizations, **Resilience Hub**, RAM, Service Catalog, Systems Manager, Trusted Advisor, **User Notifications**, Well-Architected Tool |
| **Redes y contenido** | **Application Recovery Controller**, VPC (Network Access Analyzer, NACL, SG, endpoints, Site-to-Site VPN, Flow Logs, **Verified Access**), Client VPN, CloudFront, **Verified Permissions**, Route 53 (incluye **Resolver DNS Firewall**), Direct Connect, ELB, Transit Gateway |
| **Seguridad e identidad** | Artifact, Audit Manager, ACM, CloudHSM, Cognito, Detective, Directory Service, Firewall Manager, **Automated Forensics Orchestrator for EC2**, GuardDuty, IAM, IAM Identity Center, Inspector, KMS, Macie, Network Firewall, **Private CA**, Secrets Manager, Security Hub, **Security Lake**, Shield, Shield Advanced, STS, WAF |
| **Almacenamiento** | S3, Backup, DataSync, EFS (incluye Lifecycle), FSx for Lustre |

## Fuera del alcance

- Amazon Managed Workflows for Apache Airflow (MWAA)
- AWS Payment Cryptography

## Tecnologías y conceptos

AWS CLI · AWS SDKs · Consola · Acceso remoto seguro · Gestión de certificados · Infraestructura como código (IaC)


---

[⬅️ Volver al índice](../README.md)
