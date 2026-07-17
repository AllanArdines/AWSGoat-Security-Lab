# Mitigación 1 - Amazon Macie

[Volver a la fase defensiva](../README.md)

## Objetivo

Utilizar Amazon Macie para localizar información sensible almacenada en S3, confirmar su exposición y restringir el acceso al recurso afectado.

## Proceso realizado

1. Se revisó el manual defensivo y se abrió Amazon Macie desde la consola.
2. Se creó un trabajo de clasificación para analizar buckets públicos.
3. Se seleccionaron los buckets y una configuración personalizada.
4. Dentro de los identificadores de datos se eligió la categoría **Credenciales**.
5. El trabajo generó hallazgos y permitió identificar un archivo `bob.pem` dentro de un bucket.
6. La URL pública permitió descargar el archivo, confirmando que la vulnerabilidad estaba activa.
7. En S3 se localizó el objeto y se retiró el permiso de lectura de su ACL.
8. También se revisó la política del bucket, que permitía acceso excesivo.
9. Se obtuvo el ARN de `AWS_GOAT_ROLE` y la política se restringió a ese principal autorizado.
10. Una nueva descarga devolvió `AccessDenied`, comprobando que el archivo dejó de ser público.

## Resultado

Macie permitió relacionar un hallazgo de datos sensibles con el recurso concreto que lo contenía. La corrección eliminó el acceso anónimo y mantuvo únicamente el principal requerido por la aplicación.

## Riesgo mitigado

La exposición de una llave privada puede facilitar acceso no autorizado, suplantación o compromiso de sistemas asociados. El simple almacenamiento de secretos en un bucket público representa un riesgo crítico aunque la aplicación no los muestre directamente.

## Recomendaciones adicionales

- Rotar o revocar inmediatamente cualquier llave que haya sido pública.
- Evitar almacenar claves privadas en buckets de aplicación.
- Habilitar S3 Block Public Access como configuración predeterminada.
- Utilizar Secrets Manager o Systems Manager Parameter Store para secretos.
- Programar trabajos periódicos de Macie y alertas sobre nuevos hallazgos.

## Evidencias

### Evidencia 01

Lectura del manual defensivo correspondiente a Amazon Macie.

![Lectura del manual defensivo correspondiente a Amazon Macie.](evidencias/01-p44-lectura-del-manual-defensivo-correspondiente-a-amazon.png)

### Evidencia 02

Búsqueda y acceso al servicio Amazon Macie desde la consola.

![Búsqueda y acceso al servicio Amazon Macie desde la consola.](evidencias/02-p44-b-squeda-y-acceso-al-servicio-amazon-macie-desde-la-co.png)

### Evidencia 03

Inicio de la configuración del servicio para analizar los recursos S3.

![Inicio de la configuración del servicio para analizar los recursos S3.](evidencias/03-p44-inicio-de-la-configuraci-n-del-servicio-para-analizar.png)

### Evidencia 04

Creación de un trabajo de descubrimiento para analizar buckets públicos.

![Creación de un trabajo de descubrimiento para analizar buckets públicos.](evidencias/04-p45-creaci-n-de-un-trabajo-de-descubrimiento-para-analizar.png)

### Evidencia 05

Selección de los buckets incluidos en el análisis.

![Selección de los buckets incluidos en el análisis.](evidencias/05-p45-selecci-n-de-los-buckets-incluidos-en-el-an-lisis.png)

### Evidencia 06

Elección de una configuración personalizada para el trabajo.

![Elección de una configuración personalizada para el trabajo.](evidencias/06-p45-elecci-n-de-una-configuraci-n-personalizada-para-el-tr.png)

### Evidencia 07

Selección de categorías relacionadas con credenciales dentro de los identificadores de datos.

![Selección de categorías relacionadas con credenciales dentro de los identificadores de datos.](evidencias/07-p46-selecci-n-de-categor-as-relacionadas-con-credenciales.png)

### Evidencia 08

Revisión final y envío del trabajo de clasificación de datos.

![Revisión final y envío del trabajo de clasificación de datos.](evidencias/08-p46-revisi-n-final-y-env-o-del-trabajo-de-clasificaci-n-de.png)

### Evidencia 09

Revisión de los hallazgos generados por Amazon Macie.

![Revisión de los hallazgos generados por Amazon Macie.](evidencias/09-p47-revisi-n-de-los-hallazgos-generados-por-amazon-macie.png)

### Evidencia 10

Prueba de acceso público al archivo sensible bob.pem.

![Prueba de acceso público al archivo sensible bob.pem.](evidencias/10-p47-prueba-de-acceso-p-blico-al-archivo-sensible-bob-pem.png)

### Evidencia 11

Descarga satisfactoria que confirmó la exposición del archivo.

![Descarga satisfactoria que confirmó la exposición del archivo.](evidencias/11-p47-descarga-satisfactoria-que-confirm-la-exposici-n-del-a.png)

### Evidencia 12

Navegación por el bucket S3 hasta localizar el archivo sensible.

![Navegación por el bucket S3 hasta localizar el archivo sensible.](evidencias/12-p48-navegaci-n-por-el-bucket-s3-hasta-localizar-el-archivo.png)

### Evidencia 13

Edición de la ACL para eliminar el permiso público de lectura.

![Edición de la ACL para eliminar el permiso público de lectura.](evidencias/13-p48-edici-n-de-la-acl-para-eliminar-el-permiso-p-blico-de.png)

### Evidencia 14

Revisión de la política del bucket que mantenía permisos demasiado amplios.

![Revisión de la política del bucket que mantenía permisos demasiado amplios.](evidencias/14-p49-revisi-n-de-la-pol-tica-del-bucket-que-manten-a-permis.png)

### Evidencia 15

Obtención del ARN del rol AWS_GOAT_ROLE que requiere acceso legítimo.

![Obtención del ARN del rol AWS_GOAT_ROLE que requiere acceso legítimo.](evidencias/15-p49-obtenci-n-del-arn-del-rol-aws-goat-role-que-requiere-a.png)

### Evidencia 16

Restricción de la política del bucket al principal autorizado.

![Restricción de la política del bucket al principal autorizado.](evidencias/16-p50-restricci-n-de-la-pol-tica-del-bucket-al-principal-aut.png)

### Evidencia 17

Nueva prueba de descarga bloqueada con AccessDenied, confirmando la mitigación.

![Nueva prueba de descarga bloqueada con AccessDenied, confirmando la mitigación.](evidencias/17-p50-nueva-prueba-de-descarga-bloqueada-con-accessdenied-co.png)
