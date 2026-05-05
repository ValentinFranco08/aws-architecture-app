# Arquitectura AWS - Aplicación de Productos y Pagos

## 📌 Descripción

Infraestructura serverless en AWS con arquitectura en 7 capas.

## 🧱 Capas

1. Usuario
2. Entrada (Route53, CloudFront, WAF, API Gateway)
3. Autenticación (Cognito)
4. Servicios (Lambda)
5. Base de datos (RDS, DynamoDB, S3, Redis)
6. Mensajería (SQS, SNS)
7. Monitoreo (CloudWatch)

## 🖼️ Diagrama

![Arquitectura](diagramas/aws-architecture.png)

## 🔁 Flujo

Usuario → Route53 → CloudFront → API Gateway → Lambda → DB → SQS → SNS → CloudWatch

## 📄 Respuestas

Ver archivo en /documentos/respuestas.md
