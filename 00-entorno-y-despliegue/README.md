# Preparación, aprovisionamiento y validación

[Volver al inicio](../README.md)

## Objetivo

Preparar las herramientas locales, configurar el acceso a AWS, descargar AWSGoat y desplegar el módulo 1 mediante Terraform. La fase final comprueba que el endpoint generado responde y que la aplicación se carga correctamente en el navegador.

## Proceso realizado

### 1. Requisitos previos

Se verificaron las versiones de Terraform, jq, cURL y Git. Estas herramientas se utilizaron para declarar la infraestructura, procesar resultados, validar endpoints y administrar el código fuente.

### 2. Configuración de AWS CLI

Se configuraron las credenciales del usuario IAM de laboratorio, la región `us-east-1` y el formato de salida JSON. La identidad activa se comprobó con `aws sts get-caller-identity` antes de iniciar cualquier despliegue.

### 3. Obtención del proyecto

Se clonó el repositorio de AWSGoat y se revisaron sus directorios principales: manuales de ataque, manuales de defensa, módulos Terraform y políticas.

### 4. Inicialización y planificación

Dentro del módulo 1 se ejecutó `terraform init` para instalar los proveedores y crear el archivo de bloqueo. Después, `terraform plan` permitió revisar anticipadamente los recursos que serían creados.

### 5. Aprovisionamiento

Con `terraform apply` se creó la infraestructura. La salida confirmó **44 recursos agregados**, además de los cambios requeridos por el estado del laboratorio, y mostró la URL de la aplicación.

### 6. Validación

Se consultó la URL con cURL para confirmar la entrega de HTML y posteriormente se abrió la interfaz de AWSGoat desde el navegador.

## Resultado

El entorno quedó correctamente configurado y la aplicación del módulo 1 quedó disponible para las pruebas ofensivas.

## Evidencias

### Evidencia 01

Comprobación de las versiones instaladas de Terraform, jq, cURL y Git.

![Comprobación de las versiones instaladas de Terraform, jq, cURL y Git.](evidencias/01-p04-comprobaci-n-de-las-versiones-instaladas-de-terraform.png)

### Evidencia 02

Configuración de AWS CLI con la región us-east-1 y salida en formato JSON. *(contenido sensible ocultado para publicación)*

![Configuración de AWS CLI con la región us-east-1 y salida en formato JSON.](evidencias/02-p04-configuraci-n-de-aws-cli-con-la-regi-n-us-east-1-y-sal.png)

### Evidencia 03

Validación de la identidad activa mediante aws sts get-caller-identity.

![Validación de la identidad activa mediante aws sts get-caller-identity.](evidencias/03-p04-validaci-n-de-la-identidad-activa-mediante-aws-sts-get.png)

### Evidencia 04

Verificación del usuario IAM awsgoat-admin en la consola de AWS.

![Verificación del usuario IAM awsgoat-admin en la consola de AWS.](evidencias/04-p05-verificaci-n-del-usuario-iam-awsgoat-admin-en-la-conso.png)

### Evidencia 05

Clonación del repositorio oficial de AWSGoat en el entorno local.

![Clonación del repositorio oficial de AWSGoat en el entorno local.](evidencias/05-p05-clonaci-n-del-repositorio-oficial-de-awsgoat-en-el-ent.png)

### Evidencia 06

Revisión de la estructura del proyecto después de acceder al directorio AWSGoat.

![Revisión de la estructura del proyecto después de acceder al directorio AWSGoat.](evidencias/06-p05-revisi-n-de-la-estructura-del-proyecto-despu-s-de-acce.png)

### Evidencia 07

Inicialización de Terraform y descarga de los proveedores requeridos.

![Inicialización de Terraform y descarga de los proveedores requeridos.](evidencias/07-p06-inicializaci-n-de-terraform-y-descarga-de-los-proveedo.png)

### Evidencia 08

Generación del plan de infraestructura correspondiente al módulo 1.

![Generación del plan de infraestructura correspondiente al módulo 1.](evidencias/08-p06-generaci-n-del-plan-de-infraestructura-correspondiente.png)

### Evidencia 09

Confirmación de la región configurada para las operaciones de AWS CLI.

![Confirmación de la región configurada para las operaciones de AWS CLI.](evidencias/09-p06-confirmaci-n-de-la-regi-n-configurada-para-las-operaci.png)

### Evidencia 10

Inicio del aprovisionamiento automatizado mediante terraform apply.

![Inicio del aprovisionamiento automatizado mediante terraform apply.](evidencias/10-p07-inicio-del-aprovisionamiento-automatizado-mediante-ter.png)

### Evidencia 11

Finalización del despliegue con 44 recursos creados y URL pública generada.

![Finalización del despliegue con 44 recursos creados y URL pública generada.](evidencias/11-p07-finalizaci-n-del-despliegue-con-44-recursos-creados-y.png)

### Evidencia 12

Comprobación de la respuesta HTML del endpoint público mediante cURL.

![Comprobación de la respuesta HTML del endpoint público mediante cURL.](evidencias/12-p07-comprobaci-n-de-la-respuesta-html-del-endpoint-p-blico.png)

### Evidencia 13

Acceso correcto a la interfaz web desplegada de AWSGoat.

![Acceso correcto a la interfaz web desplegada de AWSGoat.](evidencias/13-p07-acceso-correcto-a-la-interfaz-web-desplegada-de-awsgoa.png)
