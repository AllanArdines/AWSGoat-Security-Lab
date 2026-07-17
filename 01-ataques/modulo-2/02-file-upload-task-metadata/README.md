# Módulo 2 - File Upload and Task Metadata

[Volver al módulo 2](../README.md)

## Objetivo

Demostrar cómo una carga de archivos sin restricciones podía producir ejecución dentro del contenedor ECS y permitir la consulta de metadatos y credenciales del rol de tarea.

## Preparación

Se creó una instancia Ubuntu de apoyo y se habilitó el puerto `45678`. Mediante SSH se instaló Netcat y se dejó un listener esperando la conexión. El archivo PHP de prueba se configuró para comunicarse con esa instancia.

## Proceso realizado

1. Se accedió a una cuenta con permisos administrativos utilizando el reto de SQL Injection.
2. Desde **Payslips** se intentó cargar el archivo PHP. El navegador presentó `ERR_FAILED`, por lo que se inspeccionaron la cookie de sesión y el formulario.
3. Se consultó el HTML mediante cURL para identificar el parámetro requerido y la carga se repitió desde la terminal.
4. La cuenta de Mark mostró el archivo almacenado. Al abrirlo, la instancia de apoyo recibió una conexión TCP.
5. Dentro de la sesión se ejecutó `printenv`. Las variables confirmaron que la aplicación se encontraba en ECS sobre EC2 e incluyeron `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI`, el endpoint de RDS y la región.
6. Se consultó el agente ECS para obtener información del clúster y la tarea.
7. La ruta de credenciales devolvió claves temporales del rol `ecs-task-role`. Antes de documentarlas se ocultaron todos sus valores.
8. Las credenciales fueron exportadas en otra terminal y validadas con STS.
9. Aunque el rol no podía consultar IAM, sí permitió enumerar secretos y leer el secreto asociado a la base de datos RDS.

## Resultado

La falta de controles de carga permitió ejecutar un archivo en el contenedor. A partir de esa ejecución fue posible obtener credenciales temporales y acceder a información almacenada en Secrets Manager.

## Impacto

Se comprometieron el contenedor, los metadatos de la tarea y un secreto de base de datos. El alcance dependía de los permisos del rol, lo que demuestra por qué una identidad de tarea con permisos excesivos aumenta el impacto de una vulnerabilidad web.

## Mitigación recomendada

- Permitir únicamente formatos necesarios y validar tipo, contenido y extensión en el servidor.
- Almacenar archivos fuera de rutas ejecutables y renombrarlos de forma segura.
- Analizar cargas con antivirus o un flujo aislado antes de publicarlas.
- Aplicar mínimo privilegio al rol de tarea y limitar Secrets Manager a secretos concretos.
- Evitar que las aplicaciones muestren variables de entorno o errores internos.

## Evidencias

### Evidencia 01

Lectura del manual del reto File Upload and Task Metadata.

![Lectura del manual del reto File Upload and Task Metadata.](evidencias/01-p26-lectura-del-manual-del-reto-file-upload-and-task-metad.png)

### Evidencia 02

Creación de una instancia Ubuntu utilizada como receptor de la conexión remota.

![Creación de una instancia Ubuntu utilizada como receptor de la conexión remota.](evidencias/02-p26-creaci-n-de-una-instancia-ubuntu-utilizada-como-recept.png)

### Evidencia 03

Habilitación del puerto 45678 en las reglas de entrada de la instancia.

![Habilitación del puerto 45678 en las reglas de entrada de la instancia.](evidencias/03-p26-habilitaci-n-del-puerto-45678-en-las-reglas-de-entrada.png)

### Evidencia 04

Preparación de la llave privada y ajuste de sus permisos locales.

![Preparación de la llave privada y ajuste de sus permisos locales.](evidencias/04-p27-preparaci-n-de-la-llave-privada-y-ajuste-de-sus-permis.png)

### Evidencia 05

Conexión SSH a la instancia Ubuntu creada para la práctica.

![Conexión SSH a la instancia Ubuntu creada para la práctica.](evidencias/05-p27-conexi-n-ssh-a-la-instancia-ubuntu-creada-para-la-pr-c.png)

### Evidencia 06

Instalación de Netcat en el servidor receptor.

![Instalación de Netcat en el servidor receptor.](evidencias/06-p27-instalaci-n-de-netcat-en-el-servidor-receptor.png)

### Evidencia 07

Inicio de un listener en el puerto definido para recibir la conexión.

![Inicio de un listener en el puerto definido para recibir la conexión.](evidencias/07-p27-inicio-de-un-listener-en-el-puerto-definido-para-recib.png)

### Evidencia 08

Obtención de la utilidad PHP reverse shell en la instancia de apoyo.

![Obtención de la utilidad PHP reverse shell en la instancia de apoyo.](evidencias/08-p28-obtenci-n-de-la-utilidad-php-reverse-shell-en-la-insta.png)

### Evidencia 09

Configuración de la dirección IP y el puerto dentro del archivo de prueba.

![Configuración de la dirección IP y el puerto dentro del archivo de prueba.](evidencias/09-p28-configuraci-n-de-la-direcci-n-ip-y-el-puerto-dentro-de.png)

### Evidencia 10

Acceso al perfil administrativo de Jasmine mediante la inyección SQL previa.

![Acceso al perfil administrativo de Jasmine mediante la inyección SQL previa.](evidencias/10-p28-acceso-al-perfil-administrativo-de-jasmine-mediante-la.png)

### Evidencia 11

Uso del formulario Payslips para intentar cargar el archivo PHP.

![Uso del formulario Payslips para intentar cargar el archivo PHP.](evidencias/11-p29-uso-del-formulario-payslips-para-intentar-cargar-el-ar.png)

### Evidencia 12

Preparación y verificación local del archivo que sería cargado.

![Preparación y verificación local del archivo que sería cargado.](evidencias/12-p29-preparaci-n-y-verificaci-n-local-del-archivo-que-ser-a.png)

### Evidencia 13

Error ERR_FAILED presentado por el navegador durante la carga inicial.

![Error ERR_FAILED presentado por el navegador durante la carga inicial.](evidencias/13-p29-error-err-failed-presentado-por-el-navegador-durante-l.png)

### Evidencia 14

Revisión del valor de la cookie de sesión desde las herramientas del navegador. *(contenido sensible ocultado para publicación)*

![Revisión del valor de la cookie de sesión desde las herramientas del navegador.](evidencias/14-p30-revisi-n-del-valor-de-la-cookie-de-sesi-n-desde-las-he.png)

### Evidencia 15

Consulta del formulario mediante cURL para identificar el valor asociado a Mark.

![Consulta del formulario mediante cURL para identificar el valor asociado a Mark.](evidencias/15-p30-consulta-del-formulario-mediante-curl-para-identificar.png)

### Evidencia 16

Carga del archivo mediante cURL como alternativa al error del navegador.

![Carga del archivo mediante cURL como alternativa al error del navegador.](evidencias/16-p30-carga-del-archivo-mediante-curl-como-alternativa-al-er.png)

### Evidencia 17

Verificación del archivo cargado desde la sección Payslips de la cuenta de Mark.

![Verificación del archivo cargado desde la sección Payslips de la cuenta de Mark.](evidencias/17-p31-verificaci-n-del-archivo-cargado-desde-la-secci-n-pays.png)

### Evidencia 18

Conexión TCP recibida en la instancia después de abrir el archivo cargado.

![Conexión TCP recibida en la instancia después de abrir el archivo cargado.](evidencias/18-p31-conexi-n-tcp-recibida-en-la-instancia-despu-s-de-abrir.png)

### Evidencia 19

Variables del entorno que confirmaron la ejecución dentro de un contenedor ECS y expusieron rutas de credenciales.

![Variables del entorno que confirmaron la ejecución dentro de un contenedor ECS y expusieron rutas de credenciales.](evidencias/19-p32-variables-del-entorno-que-confirmaron-la-ejecuci-n-den.png)

### Evidencia 20

Consulta al agente ECS para obtener datos del clúster, la tarea y la instancia de contenedor.

![Consulta al agente ECS para obtener datos del clúster, la tarea y la instancia de contenedor.](evidencias/20-p33-consulta-al-agente-ecs-para-obtener-datos-del-cl-ster.png)

### Evidencia 21

Obtención de credenciales temporales asociadas al rol de tarea de ECS. *(contenido sensible ocultado para publicación)*

![Obtención de credenciales temporales asociadas al rol de tarea de ECS.](evidencias/21-p34-obtenci-n-de-credenciales-temporales-asociadas-al-rol.png)

### Evidencia 22

Exportación de las credenciales temporales en una terminal independiente. *(contenido sensible ocultado para publicación)*

![Exportación de las credenciales temporales en una terminal independiente.](evidencias/22-p35-exportaci-n-de-las-credenciales-temporales-en-una-term.png)

### Evidencia 23

Confirmación de la identidad asumida mediante aws sts get-caller-identity.

![Confirmación de la identidad asumida mediante aws sts get-caller-identity.](evidencias/23-p35-confirmaci-n-de-la-identidad-asumida-mediante-aws-sts.png)

### Evidencia 24

Denegación al consultar IAM, demostrando una limitación parcial del rol.

![Denegación al consultar IAM, demostrando una limitación parcial del rol.](evidencias/24-p35-denegaci-n-al-consultar-iam-demostrando-una-limitaci-n.png)

### Evidencia 25

Enumeración de secretos disponibles en AWS Secrets Manager.

![Enumeración de secretos disponibles en AWS Secrets Manager.](evidencias/25-p35-enumeraci-n-de-secretos-disponibles-en-aws-secrets-man.png)

### Evidencia 26

Lectura del secreto de RDS mediante el rol temporal comprometido. *(contenido sensible ocultado para publicación)*

![Lectura del secreto de RDS mediante el rol temporal comprometido.](evidencias/26-p36-lectura-del-secreto-de-rds-mediante-el-rol-temporal-co.png)
