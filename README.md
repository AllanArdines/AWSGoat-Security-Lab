# AWSGoat Security Lab

Proyecto académico de evaluación ofensiva y defensiva sobre **AWSGoat**, un entorno deliberadamente vulnerable desplegado en Amazon Web Services mediante Terraform.

> **Alcance:** todas las actividades documentadas se realizaron en un laboratorio controlado y autorizado. Las evidencias fueron saneadas antes de publicarse: se ocultaron claves, tokens, cookies, contraseñas, secretos y datos personales.

## Autores

- Allan Ardines
- Stalin Barahona

**Asignatura:** Administración y seguridad en entornos de la nube  
**Universidad:** Universidad Tecnológica de Panamá  
**Semestre:** I, 2026

## Objetivo

Desplegar AWSGoat, validar su funcionamiento, ejecutar los retos seleccionados de los módulos 1 y 2, analizar el impacto técnico de las vulnerabilidades y aplicar dos controles defensivos sobre Amazon S3: **Amazon Macie** y **AWS IAM Access Analyzer**.

## Contenido desarrollado

| Fase | Módulo o control | Actividades realizadas |
|---|---|---|
| Preparación | Entorno y Terraform | Requisitos, AWS CLI, clonación, `terraform init`, `plan`, `apply` y validación |
| Ataque | Módulo 1 | Reflected XSS, SQL Injection, IDOR y Sensitive Data Exposure |
| Ataque | Módulo 2 | SQL Injection, File Upload and Task Metadata, ECS Breakout and Instance Metadata |
| Defensa | Amazon Macie | Descubrimiento de archivo sensible y restricción de su acceso en S3 |
| Defensa | IAM Access Analyzer | Detección de acceso público, corrección de `s3:ListBucket` y tratamiento de hallazgos |

> El módulo 2 incluye **tres retos ejecutados**. El manual del laboratorio contiene un cuarto archivo, pero no forma parte de las actividades desarrolladas ni de este repositorio.

## Estructura

```text
AWSGoat-Security-Lab/
├── 00-entorno-y-despliegue/
├── 01-ataques/
│   ├── modulo-1/
│   │   ├── 01-reflected-xss/
│   │   ├── 02-sql-injection/
│   │   ├── 03-idor/
│   │   └── 04-sensitive-data-exposure/
│   └── modulo-2/
│       ├── 01-sql-injection/
│       ├── 02-file-upload-task-metadata/
│       └── 03-ecs-breakout-instance-metadata/
├── 02-defensa/
│   ├── 01-amazon-macie/
│   └── 02-iam-access-analyzer/
├── HALLAZGOS.md
├── CONCLUSIONES.md
├── EVIDENCIAS.md
└── SECURITY.md
```

## Navegación

- [Preparación, aprovisionamiento y validación](00-entorno-y-despliegue/README.md)
- [Fase ofensiva](01-ataques/README.md)
  - [Módulo 1](01-ataques/modulo-1/README.md)
  - [Módulo 2](01-ataques/modulo-2/README.md)
- [Fase defensiva](02-defensa/README.md)
  - [Amazon Macie](02-defensa/01-amazon-macie/README.md)
  - [AWS IAM Access Analyzer](02-defensa/02-iam-access-analyzer/README.md)
- [Matriz de hallazgos](HALLAZGOS.md)
- [Inventario de evidencias](EVIDENCIAS.md)
- [Conclusiones](CONCLUSIONES.md)
- [Consideraciones de seguridad](SECURITY.md)

## Servicios y herramientas utilizados

**AWS:** IAM, S3, API Gateway, Lambda, DynamoDB, ECS, EC2, RDS, Secrets Manager, Amazon Macie e IAM Access Analyzer.  
**Herramientas:** Terraform, AWS CLI, Git, cURL, jq, Burp Suite, OWASP ZAP, Netcat, SSH, Vim, Python, GCC y utilidades Linux.

## Resultado general

Las pruebas demostraron que una vulnerabilidad en la aplicación puede convertirse en una cadena de compromiso más amplia. En el módulo 1 se afectaron la ejecución de contenido en el navegador, la confidencialidad de datos y la autorización entre usuarios. En el módulo 2 se avanzó desde un bypass de autenticación y una carga de archivos hasta el acceso a metadatos de ECS, secretos de AWS, escalada dentro del contenedor, escape hacia el host y consulta de credenciales temporales de la instancia. La fase defensiva permitió detectar y reducir exposición pública en S3 mediante clasificación de datos y análisis de políticas.
