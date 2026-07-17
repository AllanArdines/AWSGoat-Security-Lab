# Ataques - Módulo 2

[Volver a la fase ofensiva](../README.md)

## Alcance ejecutado

El módulo 2 fue desplegado por separado y se trabajaron **tres retos**:

1. [SQL Injection](01-sql-injection/README.md)
2. [File Upload and Task Metadata](02-file-upload-task-metadata/README.md)
3. [ECS Breakout and Instance Metadata](03-ecs-breakout-instance-metadata/README.md)

Aunque el directorio de manuales mostraba un cuarto archivo, ese reto no fue desarrollado y por ello no se presenta como actividad completada.

## Despliegue

Se revisaron los manuales disponibles y se ejecutó `terraform apply` en el módulo 2. Terraform creó los recursos requeridos y devolvió la URL del balanceador que apuntaba al formulario `login.php`.

## Cadena evaluada

```text
SQL Injection
      ↓
Acceso a cuentas y privilegios
      ↓
Carga de archivo PHP
      ↓
Shell en el contenedor ECS
      ↓
Metadatos y rol de tarea
      ↓
Secrets Manager
      ↓
Escalada a root en el contenedor
      ↓
Escape hacia el host EC2
      ↓
IMDS y rol de instancia
```

## Evidencias de preparación

### Evidencia 01

Revisión de los manuales disponibles para el módulo 2 de AWSGoat.

![Revisión de los manuales disponibles para el módulo 2 de AWSGoat.](evidencias/01-p19-revisi-n-de-los-manuales-disponibles-para-el-m-dulo-2.png)

### Evidencia 02

Despliegue del módulo 2 y obtención de la URL del portal vulnerable.

![Despliegue del módulo 2 y obtención de la URL del portal vulnerable.](evidencias/02-p19-despliegue-del-m-dulo-2-y-obtenci-n-de-la-url-del-port.png)
