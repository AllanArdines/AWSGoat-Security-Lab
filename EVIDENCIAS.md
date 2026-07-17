# Inventario de evidencias

[Volver al inicio](README.md)

**Total:** 126 evidencias extraídas del informe y organizadas por actividad.

## 00-entorno-y-despliegue

| # | Página | Archivo | Descripción | Saneada |
|---:|---:|---|---|---|
| 1 | 4 | [`01-p04-comprobaci-n-de-las-versiones-instaladas-de-terraform.png`](00-entorno-y-despliegue/evidencias/01-p04-comprobaci-n-de-las-versiones-instaladas-de-terraform.png) | Comprobación de las versiones instaladas de Terraform, jq, cURL y Git. | No |
| 2 | 4 | [`02-p04-configuraci-n-de-aws-cli-con-la-regi-n-us-east-1-y-sal.png`](00-entorno-y-despliegue/evidencias/02-p04-configuraci-n-de-aws-cli-con-la-regi-n-us-east-1-y-sal.png) | Configuración de AWS CLI con la región us-east-1 y salida en formato JSON. | Sí |
| 3 | 4 | [`03-p04-validaci-n-de-la-identidad-activa-mediante-aws-sts-get.png`](00-entorno-y-despliegue/evidencias/03-p04-validaci-n-de-la-identidad-activa-mediante-aws-sts-get.png) | Validación de la identidad activa mediante aws sts get-caller-identity. | No |
| 4 | 5 | [`04-p05-verificaci-n-del-usuario-iam-awsgoat-admin-en-la-conso.png`](00-entorno-y-despliegue/evidencias/04-p05-verificaci-n-del-usuario-iam-awsgoat-admin-en-la-conso.png) | Verificación del usuario IAM awsgoat-admin en la consola de AWS. | No |
| 5 | 5 | [`05-p05-clonaci-n-del-repositorio-oficial-de-awsgoat-en-el-ent.png`](00-entorno-y-despliegue/evidencias/05-p05-clonaci-n-del-repositorio-oficial-de-awsgoat-en-el-ent.png) | Clonación del repositorio oficial de AWSGoat en el entorno local. | No |
| 6 | 5 | [`06-p05-revisi-n-de-la-estructura-del-proyecto-despu-s-de-acce.png`](00-entorno-y-despliegue/evidencias/06-p05-revisi-n-de-la-estructura-del-proyecto-despu-s-de-acce.png) | Revisión de la estructura del proyecto después de acceder al directorio AWSGoat. | No |
| 7 | 6 | [`07-p06-inicializaci-n-de-terraform-y-descarga-de-los-proveedo.png`](00-entorno-y-despliegue/evidencias/07-p06-inicializaci-n-de-terraform-y-descarga-de-los-proveedo.png) | Inicialización de Terraform y descarga de los proveedores requeridos. | No |
| 8 | 6 | [`08-p06-generaci-n-del-plan-de-infraestructura-correspondiente.png`](00-entorno-y-despliegue/evidencias/08-p06-generaci-n-del-plan-de-infraestructura-correspondiente.png) | Generación del plan de infraestructura correspondiente al módulo 1. | No |
| 9 | 6 | [`09-p06-confirmaci-n-de-la-regi-n-configurada-para-las-operaci.png`](00-entorno-y-despliegue/evidencias/09-p06-confirmaci-n-de-la-regi-n-configurada-para-las-operaci.png) | Confirmación de la región configurada para las operaciones de AWS CLI. | No |
| 10 | 7 | [`10-p07-inicio-del-aprovisionamiento-automatizado-mediante-ter.png`](00-entorno-y-despliegue/evidencias/10-p07-inicio-del-aprovisionamiento-automatizado-mediante-ter.png) | Inicio del aprovisionamiento automatizado mediante terraform apply. | No |
| 11 | 7 | [`11-p07-finalizaci-n-del-despliegue-con-44-recursos-creados-y.png`](00-entorno-y-despliegue/evidencias/11-p07-finalizaci-n-del-despliegue-con-44-recursos-creados-y.png) | Finalización del despliegue con 44 recursos creados y URL pública generada. | No |
| 12 | 7 | [`12-p07-comprobaci-n-de-la-respuesta-html-del-endpoint-p-blico.png`](00-entorno-y-despliegue/evidencias/12-p07-comprobaci-n-de-la-respuesta-html-del-endpoint-p-blico.png) | Comprobación de la respuesta HTML del endpoint público mediante cURL. | No |
| 13 | 7 | [`13-p07-acceso-correcto-a-la-interfaz-web-desplegada-de-awsgoa.png`](00-entorno-y-despliegue/evidencias/13-p07-acceso-correcto-a-la-interfaz-web-desplegada-de-awsgoa.png) | Acceso correcto a la interfaz web desplegada de AWSGoat. | No |

## 01-ataques/modulo-1/01-reflected-xss

| # | Página | Archivo | Descripción | Saneada |
|---:|---:|---|---|---|
| 1 | 8 | [`01-p08-b-squeda-normal-utilizada-como-l-nea-base-para-comprob.png`](01-ataques/modulo-1/01-reflected-xss/evidencias/01-p08-b-squeda-normal-utilizada-como-l-nea-base-para-comprob.png) | Búsqueda normal utilizada como línea base para comprobar el campo de entrada. | No |
| 2 | 8 | [`02-p08-prueba-inicial-con-una-etiqueta-script-que-no-produjo.png`](01-ataques/modulo-1/01-reflected-xss/evidencias/02-p08-prueba-inicial-con-una-etiqueta-script-que-no-produjo.png) | Prueba inicial con una etiqueta script que no produjo la alerta esperada. | No |
| 3 | 9 | [`03-p09-ejecuci-n-de-una-carga-basada-en-onerror-confirmando-e.png`](01-ataques/modulo-1/01-reflected-xss/evidencias/03-p09-ejecuci-n-de-una-carga-basada-en-onerror-confirmando-e.png) | Ejecución de una carga basada en onerror, confirmando el XSS reflejado. | No |

## 01-ataques/modulo-1/02-sql-injection

| # | Página | Archivo | Descripción | Saneada |
|---:|---:|---|---|---|
| 1 | 9 | [`01-p09-identificaci-n-de-los-par-metros-value-y-authlevel-en.png`](01-ataques/modulo-1/02-sql-injection/evidencias/01-p09-identificaci-n-de-los-par-metros-value-y-authlevel-en.png) | Identificación de los parámetros value y authLevel en la solicitud de búsqueda. | No |
| 2 | 10 | [`02-p10-intercepci-n-de-la-solicitud-post-enviada-al-endpoint.png`](01-ataques/modulo-1/02-sql-injection/evidencias/02-p10-intercepci-n-de-la-solicitud-post-enviada-al-endpoint.png) | Intercepción de la solicitud POST enviada al endpoint de búsqueda de usuarios. | Sí |
| 3 | 10 | [`03-p10-env-o-de-la-solicitud-capturada-a-burp-repeater-para-m.png`](01-ataques/modulo-1/02-sql-injection/evidencias/03-p10-env-o-de-la-solicitud-capturada-a-burp-repeater-para-m.png) | Envío de la solicitud capturada a Burp Repeater para modificarla manualmente. | Sí |
| 4 | 11 | [`04-p11-inserci-n-de-una-condici-n-siempre-verdadera-en-los-pa.png`](01-ataques/modulo-1/02-sql-injection/evidencias/04-p11-inserci-n-de-una-condici-n-siempre-verdadera-en-los-pa.png) | Inserción de una condición siempre verdadera en los parámetros de la consulta. | Sí |
| 5 | 11 | [`05-p11-respuesta-satisfactoria-que-devolvi-informaci-n-de-m-l.png`](01-ataques/modulo-1/02-sql-injection/evidencias/05-p11-respuesta-satisfactoria-que-devolvi-informaci-n-de-m-l.png) | Respuesta satisfactoria que devolvió información de múltiples usuarios. | Sí |

## 01-ataques/modulo-1/03-idor

| # | Página | Archivo | Descripción | Saneada |
|---:|---:|---|---|---|
| 1 | 12 | [`01-p12-acceso-inicial-al-panel-con-una-cuenta-de-usuario-aute.png`](01-ataques/modulo-1/03-idor/evidencias/01-p12-acceso-inicial-al-panel-con-una-cuenta-de-usuario-aute.png) | Acceso inicial al panel con una cuenta de usuario autenticada. | No |
| 2 | 12 | [`02-p12-generaci-n-de-una-solicitud-leg-tima-de-cambio-de-cont.png`](01-ataques/modulo-1/03-idor/evidencias/02-p12-generaci-n-de-una-solicitud-leg-tima-de-cambio-de-cont.png) | Generación de una solicitud legítima de cambio de contraseña desde el perfil. | Sí |
| 3 | 13 | [`03-p13-activaci-n-de-la-interceptaci-n-para-capturar-la-solic.png`](01-ataques/modulo-1/03-idor/evidencias/03-p13-activaci-n-de-la-interceptaci-n-para-capturar-la-solic.png) | Activación de la interceptación para capturar la solicitud de cambio de contraseña. | No |
| 4 | 13 | [`04-p13-solicitud-capturada-con-el-identificador-del-usuario-a.png`](01-ataques/modulo-1/03-idor/evidencias/04-p13-solicitud-capturada-con-el-identificador-del-usuario-a.png) | Solicitud capturada con el identificador del usuario autenticado y la nueva contraseña. | Sí |
| 5 | 14 | [`05-p14-respuesta-de-error-obtenida-al-utilizar-un-identificad.png`](01-ataques/modulo-1/03-idor/evidencias/05-p14-respuesta-de-error-obtenida-al-utilizar-un-identificad.png) | Respuesta de error obtenida al utilizar un identificador inexistente. | No |
| 6 | 14 | [`06-p14-modificaci-n-del-par-metro-id-para-apuntar-al-usuario.png`](01-ataques/modulo-1/03-idor/evidencias/06-p14-modificaci-n-del-par-metro-id-para-apuntar-al-usuario.png) | Modificación del parámetro id para apuntar al usuario con identificador 1. | Sí |
| 7 | 15 | [`07-p15-confirmaci-n-http-200-del-cambio-de-contrase-a-aplicad.png`](01-ataques/modulo-1/03-idor/evidencias/07-p15-confirmaci-n-http-200-del-cambio-de-contrase-a-aplicad.png) | Confirmación HTTP 200 del cambio de contraseña aplicado a otra cuenta. | No |
| 8 | 15 | [`08-p15-consulta-de-usuarios-utilizada-para-identificar-la-cue.png`](01-ataques/modulo-1/03-idor/evidencias/08-p15-consulta-de-usuarios-utilizada-para-identificar-la-cue.png) | Consulta de usuarios utilizada para identificar la cuenta asociada al id 1. | Sí |
| 9 | 16 | [`09-p16-inicio-de-sesi-n-con-las-credenciales-modificadas-de-l.png`](01-ataques/modulo-1/03-idor/evidencias/09-p16-inicio-de-sesi-n-con-las-credenciales-modificadas-de-l.png) | Inicio de sesión con las credenciales modificadas de la cuenta objetivo. | Sí |
| 10 | 16 | [`10-p16-comprobaci-n-del-acceso-exitoso-al-perfil-pertenecient.png`](01-ataques/modulo-1/03-idor/evidencias/10-p16-comprobaci-n-del-acceso-exitoso-al-perfil-pertenecient.png) | Comprobación del acceso exitoso al perfil perteneciente a otro usuario. | Sí |

## 01-ataques/modulo-1/04-sensitive-data-exposure

| # | Página | Archivo | Descripción | Saneada |
|---:|---:|---|---|---|
| 1 | 17 | [`01-p17-localizaci-n-del-endpoint-v1-list-posts-mediante-las-s.png`](01-ataques/modulo-1/04-sensitive-data-exposure/evidencias/01-p17-localizaci-n-del-endpoint-v1-list-posts-mediante-las-s.png) | Localización del endpoint /v1/list-posts mediante las solicitudes de red. | No |
| 2 | 17 | [`02-p17-carga-del-endpoint-en-owasp-zap-para-preparar-el-proce.png`](01-ataques/modulo-1/04-sensitive-data-exposure/evidencias/02-p17-carga-del-endpoint-en-owasp-zap-para-preparar-el-proce.png) | Carga del endpoint en OWASP ZAP para preparar el proceso de fuzzing. | No |
| 3 | 18 | [`03-p18-selecci-n-de-una-lista-de-palabras-como-conjunto-de-ca.png`](01-ataques/modulo-1/04-sensitive-data-exposure/evidencias/03-p18-selecci-n-de-una-lista-de-palabras-como-conjunto-de-ca.png) | Selección de una lista de palabras como conjunto de cargas para descubrir rutas. | No |
| 4 | 18 | [`04-p18-definici-n-del-nombre-del-endpoint-como-posici-n-de-re.png`](01-ataques/modulo-1/04-sensitive-data-exposure/evidencias/04-p18-definici-n-del-nombre-del-endpoint-como-posici-n-de-re.png) | Definición del nombre del endpoint como posición de reemplazo del fuzzer. | No |
| 5 | 18 | [`05-p18-resultado-del-fuzzing-dump-respondi-200-ok-y-las-dem-s.png`](01-ataques/modulo-1/04-sensitive-data-exposure/evidencias/05-p18-resultado-del-fuzzing-dump-respondi-200-ok-y-las-dem-s.png) | Resultado del fuzzing: /dump respondió 200 OK y las demás rutas fueron rechazadas. | No |
| 6 | 19 | [`06-p19-acceso-directo-a-v1-dump-demostrando-la-exposici-n-de.png`](01-ataques/modulo-1/04-sensitive-data-exposure/evidencias/06-p19-acceso-directo-a-v1-dump-demostrando-la-exposici-n-de.png) | Acceso directo a /v1/dump, demostrando la exposición de datos sin autorización. | Sí |

## 01-ataques/modulo-2

| # | Página | Archivo | Descripción | Saneada |
|---:|---:|---|---|---|
| 1 | 19 | [`01-p19-revisi-n-de-los-manuales-disponibles-para-el-m-dulo-2.png`](01-ataques/modulo-2/evidencias/01-p19-revisi-n-de-los-manuales-disponibles-para-el-m-dulo-2.png) | Revisión de los manuales disponibles para el módulo 2 de AWSGoat. | No |
| 2 | 19 | [`02-p19-despliegue-del-m-dulo-2-y-obtenci-n-de-la-url-del-port.png`](01-ataques/modulo-2/evidencias/02-p19-despliegue-del-m-dulo-2-y-obtenci-n-de-la-url-del-port.png) | Despliegue del módulo 2 y obtención de la URL del portal vulnerable. | No |

## 01-ataques/modulo-2/01-sql-injection

| # | Página | Archivo | Descripción | Saneada |
|---:|---:|---|---|---|
| 1 | 20 | [`01-p20-lectura-del-manual-correspondiente-al-reto-de-sql-inje.png`](01-ataques/modulo-2/01-sql-injection/evidencias/01-p20-lectura-del-manual-correspondiente-al-reto-de-sql-inje.png) | Lectura del manual correspondiente al reto de SQL Injection del módulo 2. | No |
| 2 | 20 | [`02-p20-acceso-al-formulario-de-autenticaci-n-del-portal-de-n.png`](01-ataques/modulo-2/01-sql-injection/evidencias/02-p20-acceso-al-formulario-de-autenticaci-n-del-portal-de-n.png) | Acceso al formulario de autenticación del portal de nómina. | No |
| 3 | 21 | [`03-p21-validaci-n-del-navegador-que-imped-a-utilizar-el-paylo.png`](01-ataques/modulo-2/01-sql-injection/evidencias/03-p21-validaci-n-del-navegador-que-imped-a-utilizar-el-paylo.png) | Validación del navegador que impedía utilizar el payload por el tipo email. | No |
| 4 | 21 | [`04-p21-cambio-temporal-del-tipo-de-campo-de-email-a-texto-des.png`](01-ataques/modulo-2/01-sql-injection/evidencias/04-p21-cambio-temporal-del-tipo-de-campo-de-email-a-texto-des.png) | Cambio temporal del tipo de campo de email a texto desde las herramientas de desarrollo. | No |
| 5 | 22 | [`05-p22-inyecci-n-sql-utilizada-para-omitir-la-validaci-n-de-c.png`](01-ataques/modulo-2/01-sql-injection/evidencias/05-p22-inyecci-n-sql-utilizada-para-omitir-la-validaci-n-de-c.png) | Inyección SQL utilizada para omitir la validación de credenciales. | No |
| 6 | 22 | [`06-p22-acceso-a-la-cuenta-de-mark-huston-sin-conocer-su-contr.png`](01-ataques/modulo-2/01-sql-injection/evidencias/06-p22-acceso-a-la-cuenta-de-mark-huston-sin-conocer-su-contr.png) | Acceso a la cuenta de Mark Huston sin conocer su contraseña. | No |
| 7 | 23 | [`07-p23-payload-con-limit-4-para-alterar-el-registro-seleccion.png`](01-ataques/modulo-2/01-sql-injection/evidencias/07-p23-payload-con-limit-4-para-alterar-el-registro-seleccion.png) | Payload con LIMIT 4 para alterar el registro seleccionado por la consulta. | No |
| 8 | 23 | [`08-p23-acceso-obtenido-a-la-cuenta-de-alice-white-mediante-la.png`](01-ataques/modulo-2/01-sql-injection/evidencias/08-p23-acceso-obtenido-a-la-cuenta-de-alice-white-mediante-la.png) | Acceso obtenido a la cuenta de Alice White mediante la selección del registro. | No |
| 9 | 24 | [`09-p24-payload-con-limit-3-utilizado-desde-el-formulario-de-a.png`](01-ataques/modulo-2/01-sql-injection/evidencias/09-p24-payload-con-limit-3-utilizado-desde-el-formulario-de-a.png) | Payload con LIMIT 3 utilizado desde el formulario de autenticación. | No |
| 10 | 24 | [`10-p24-acceso-obtenido-a-la-cuenta-de-jasmine-mediante-el-reg.png`](01-ataques/modulo-2/01-sql-injection/evidencias/10-p24-acceso-obtenido-a-la-cuenta-de-jasmine-mediante-el-reg.png) | Acceso obtenido a la cuenta de Jasmine mediante el registro seleccionado. | No |
| 11 | 25 | [`11-p25-inyecci-n-con-order-by-id-desc-para-priorizar-el-usuar.png`](01-ataques/modulo-2/01-sql-injection/evidencias/11-p25-inyecci-n-con-order-by-id-desc-para-priorizar-el-usuar.png) | Inyección con ORDER BY id DESC para priorizar el usuario con mayor identificador. | No |
| 12 | 25 | [`12-p25-acceso-a-una-cuenta-con-privilegios-elevados-debido-al.png`](01-ataques/modulo-2/01-sql-injection/evidencias/12-p25-acceso-a-una-cuenta-con-privilegios-elevados-debido-al.png) | Acceso a una cuenta con privilegios elevados debido al orden de la consulta. | No |

## 01-ataques/modulo-2/02-file-upload-task-metadata

| # | Página | Archivo | Descripción | Saneada |
|---:|---:|---|---|---|
| 1 | 26 | [`01-p26-lectura-del-manual-del-reto-file-upload-and-task-metad.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/01-p26-lectura-del-manual-del-reto-file-upload-and-task-metad.png) | Lectura del manual del reto File Upload and Task Metadata. | No |
| 2 | 26 | [`02-p26-creaci-n-de-una-instancia-ubuntu-utilizada-como-recept.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/02-p26-creaci-n-de-una-instancia-ubuntu-utilizada-como-recept.png) | Creación de una instancia Ubuntu utilizada como receptor de la conexión remota. | No |
| 3 | 26 | [`03-p26-habilitaci-n-del-puerto-45678-en-las-reglas-de-entrada.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/03-p26-habilitaci-n-del-puerto-45678-en-las-reglas-de-entrada.png) | Habilitación del puerto 45678 en las reglas de entrada de la instancia. | No |
| 4 | 27 | [`04-p27-preparaci-n-de-la-llave-privada-y-ajuste-de-sus-permis.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/04-p27-preparaci-n-de-la-llave-privada-y-ajuste-de-sus-permis.png) | Preparación de la llave privada y ajuste de sus permisos locales. | No |
| 5 | 27 | [`05-p27-conexi-n-ssh-a-la-instancia-ubuntu-creada-para-la-pr-c.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/05-p27-conexi-n-ssh-a-la-instancia-ubuntu-creada-para-la-pr-c.png) | Conexión SSH a la instancia Ubuntu creada para la práctica. | No |
| 6 | 27 | [`06-p27-instalaci-n-de-netcat-en-el-servidor-receptor.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/06-p27-instalaci-n-de-netcat-en-el-servidor-receptor.png) | Instalación de Netcat en el servidor receptor. | No |
| 7 | 27 | [`07-p27-inicio-de-un-listener-en-el-puerto-definido-para-recib.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/07-p27-inicio-de-un-listener-en-el-puerto-definido-para-recib.png) | Inicio de un listener en el puerto definido para recibir la conexión. | No |
| 8 | 28 | [`08-p28-obtenci-n-de-la-utilidad-php-reverse-shell-en-la-insta.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/08-p28-obtenci-n-de-la-utilidad-php-reverse-shell-en-la-insta.png) | Obtención de la utilidad PHP reverse shell en la instancia de apoyo. | No |
| 9 | 28 | [`09-p28-configuraci-n-de-la-direcci-n-ip-y-el-puerto-dentro-de.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/09-p28-configuraci-n-de-la-direcci-n-ip-y-el-puerto-dentro-de.png) | Configuración de la dirección IP y el puerto dentro del archivo de prueba. | No |
| 10 | 28 | [`10-p28-acceso-al-perfil-administrativo-de-jasmine-mediante-la.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/10-p28-acceso-al-perfil-administrativo-de-jasmine-mediante-la.png) | Acceso al perfil administrativo de Jasmine mediante la inyección SQL previa. | No |
| 11 | 29 | [`11-p29-uso-del-formulario-payslips-para-intentar-cargar-el-ar.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/11-p29-uso-del-formulario-payslips-para-intentar-cargar-el-ar.png) | Uso del formulario Payslips para intentar cargar el archivo PHP. | No |
| 12 | 29 | [`12-p29-preparaci-n-y-verificaci-n-local-del-archivo-que-ser-a.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/12-p29-preparaci-n-y-verificaci-n-local-del-archivo-que-ser-a.png) | Preparación y verificación local del archivo que sería cargado. | No |
| 13 | 29 | [`13-p29-error-err-failed-presentado-por-el-navegador-durante-l.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/13-p29-error-err-failed-presentado-por-el-navegador-durante-l.png) | Error ERR_FAILED presentado por el navegador durante la carga inicial. | No |
| 14 | 30 | [`14-p30-revisi-n-del-valor-de-la-cookie-de-sesi-n-desde-las-he.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/14-p30-revisi-n-del-valor-de-la-cookie-de-sesi-n-desde-las-he.png) | Revisión del valor de la cookie de sesión desde las herramientas del navegador. | Sí |
| 15 | 30 | [`15-p30-consulta-del-formulario-mediante-curl-para-identificar.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/15-p30-consulta-del-formulario-mediante-curl-para-identificar.png) | Consulta del formulario mediante cURL para identificar el valor asociado a Mark. | No |
| 16 | 30 | [`16-p30-carga-del-archivo-mediante-curl-como-alternativa-al-er.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/16-p30-carga-del-archivo-mediante-curl-como-alternativa-al-er.png) | Carga del archivo mediante cURL como alternativa al error del navegador. | No |
| 17 | 31 | [`17-p31-verificaci-n-del-archivo-cargado-desde-la-secci-n-pays.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/17-p31-verificaci-n-del-archivo-cargado-desde-la-secci-n-pays.png) | Verificación del archivo cargado desde la sección Payslips de la cuenta de Mark. | No |
| 18 | 31 | [`18-p31-conexi-n-tcp-recibida-en-la-instancia-despu-s-de-abrir.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/18-p31-conexi-n-tcp-recibida-en-la-instancia-despu-s-de-abrir.png) | Conexión TCP recibida en la instancia después de abrir el archivo cargado. | No |
| 19 | 32 | [`19-p32-variables-del-entorno-que-confirmaron-la-ejecuci-n-den.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/19-p32-variables-del-entorno-que-confirmaron-la-ejecuci-n-den.png) | Variables del entorno que confirmaron la ejecución dentro de un contenedor ECS y expusieron rutas de credenciales. | No |
| 20 | 33 | [`20-p33-consulta-al-agente-ecs-para-obtener-datos-del-cl-ster.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/20-p33-consulta-al-agente-ecs-para-obtener-datos-del-cl-ster.png) | Consulta al agente ECS para obtener datos del clúster, la tarea y la instancia de contenedor. | No |
| 21 | 34 | [`21-p34-obtenci-n-de-credenciales-temporales-asociadas-al-rol.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/21-p34-obtenci-n-de-credenciales-temporales-asociadas-al-rol.png) | Obtención de credenciales temporales asociadas al rol de tarea de ECS. | Sí |
| 22 | 35 | [`22-p35-exportaci-n-de-las-credenciales-temporales-en-una-term.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/22-p35-exportaci-n-de-las-credenciales-temporales-en-una-term.png) | Exportación de las credenciales temporales en una terminal independiente. | Sí |
| 23 | 35 | [`23-p35-confirmaci-n-de-la-identidad-asumida-mediante-aws-sts.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/23-p35-confirmaci-n-de-la-identidad-asumida-mediante-aws-sts.png) | Confirmación de la identidad asumida mediante aws sts get-caller-identity. | No |
| 24 | 35 | [`24-p35-denegaci-n-al-consultar-iam-demostrando-una-limitaci-n.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/24-p35-denegaci-n-al-consultar-iam-demostrando-una-limitaci-n.png) | Denegación al consultar IAM, demostrando una limitación parcial del rol. | No |
| 25 | 35 | [`25-p35-enumeraci-n-de-secretos-disponibles-en-aws-secrets-man.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/25-p35-enumeraci-n-de-secretos-disponibles-en-aws-secrets-man.png) | Enumeración de secretos disponibles en AWS Secrets Manager. | No |
| 26 | 36 | [`26-p36-lectura-del-secreto-de-rds-mediante-el-rol-temporal-co.png`](01-ataques/modulo-2/02-file-upload-task-metadata/evidencias/26-p36-lectura-del-secreto-de-rds-mediante-el-rol-temporal-co.png) | Lectura del secreto de RDS mediante el rol temporal comprometido. | Sí |

## 01-ataques/modulo-2/03-ecs-breakout-instance-metadata

| # | Página | Archivo | Descripción | Saneada |
|---:|---:|---|---|---|
| 1 | 36 | [`01-p36-lectura-del-manual-del-reto-ecs-breakout-and-instance.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/01-p36-lectura-del-manual-del-reto-ecs-breakout-and-instance.png) | Lectura del manual del reto ECS Breakout and Instance Metadata. | No |
| 2 | 36 | [`02-p36-comprobaciones-iniciales-que-mostraron-las-restriccion.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/02-p36-comprobaciones-iniciales-que-mostraron-las-restriccion.png) | Comprobaciones iniciales que mostraron las restricciones del usuario www-data. | No |
| 3 | 37 | [`03-p37-revisi-n-de-capacidades-linux-y-detecci-n-de-cap-sys-p.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/03-p37-revisi-n-de-capacidades-linux-y-detecci-n-de-cap-sys-p.png) | Revisión de capacidades Linux y detección de CAP_SYS_PTRACE. | No |
| 4 | 37 | [`04-p37-consulta-de-permisos-sudo-disponibles-para-el-usuario.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/04-p37-consulta-de-permisos-sudo-disponibles-para-el-usuario.png) | Consulta de permisos sudo disponibles para el usuario www-data. | No |
| 5 | 37 | [`05-p37-ejecuci-n-de-vim-con-privilegios-elevados-conforme-a-l.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/05-p37-ejecuci-n-de-vim-con-privilegios-elevados-conforme-a-l.png) | Ejecución de Vim con privilegios elevados conforme a la regla insegura de sudoers. | No |
| 6 | 38 | [`06-p38-obtenci-n-de-una-shell-con-privilegios-de-root-mediant.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/06-p38-obtenci-n-de-una-shell-con-privilegios-de-root-mediant.png) | Obtención de una shell con privilegios de root mediante la ejecución de comandos desde Vim. | No |
| 7 | 38 | [`07-p38-confirmaci-n-de-la-escalada-de-www-data-a-root-dentro.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/07-p38-confirmaci-n-de-la-escalada-de-www-data-a-root-dentro.png) | Confirmación de la escalada de www-data a root dentro del contenedor. | No |
| 8 | 39 | [`08-p39-verificaci-n-de-cap-sys-ptrace-despu-s-de-obtener-priv.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/08-p39-verificaci-n-de-cap-sys-ptrace-despu-s-de-obtener-priv.png) | Verificación de CAP_SYS_PTRACE después de obtener privilegios administrativos. | No |
| 9 | 39 | [`09-p39-enumeraci-n-de-procesos-activos-mediante-ps-ef.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/09-p39-enumeraci-n-de-procesos-activos-mediante-ps-ef.png) | Enumeración de procesos activos mediante ps -ef. | No |
| 10 | 39 | [`10-p39-identificaci-n-del-proceso-python-utilizado-como-objet.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/10-p39-identificaci-n-del-proceso-python-utilizado-como-objet.png) | Identificación del proceso Python utilizado como objetivo de la inyección. | No |
| 11 | 40 | [`11-p40-creaci-n-de-una-terminal-interactiva-con-python-y-el-m.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/11-p40-creaci-n-de-una-terminal-interactiva-con-python-y-el-m.png) | Creación de una terminal interactiva con Python y el módulo pty. | No |
| 12 | 40 | [`12-p40-revisi-n-del-c-digo-fuente-inject-c-antes-de-compilarl.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/12-p40-revisi-n-del-c-digo-fuente-inject-c-antes-de-compilarl.png) | Revisión del código fuente inject.c antes de compilarlo. | No |
| 13 | 40 | [`13-p40-compilaci-n-del-programa-de-inyecci-n-mediante-gcc.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/13-p40-compilaci-n-del-programa-de-inyecci-n-mediante-gcc.png) | Compilación del programa de inyección mediante gcc. | No |
| 14 | 41 | [`14-p41-ejecuci-n-del-programa-inject-sobre-el-proceso-python.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/14-p41-ejecuci-n-del-programa-inject-sobre-el-proceso-python.png) | Ejecución del programa inject sobre el proceso Python seleccionado. | No |
| 15 | 41 | [`15-p41-conexi-n-al-bind-shell-y-confirmaci-n-del-acceso-root.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/15-p41-conexi-n-al-bind-shell-y-confirmaci-n-del-acceso-root.png) | Conexión al bind shell y confirmación del acceso root al sistema anfitrión. | No |
| 16 | 42 | [`16-p42-consulta-del-instance-metadata-service-desde-el-host-c.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/16-p42-consulta-del-instance-metadata-service-desde-el-host-c.png) | Consulta del Instance Metadata Service desde el host comprometido. | No |
| 17 | 42 | [`17-p42-identificaci-n-del-rol-iam-ecs-instance-role-asociado.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/17-p42-identificaci-n-del-rol-iam-ecs-instance-role-asociado.png) | Identificación del rol IAM ecs-instance-role asociado a la instancia EC2. | No |
| 18 | 43 | [`18-p43-obtenci-n-de-credenciales-temporales-del-rol-de-instan.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/18-p43-obtenci-n-de-credenciales-temporales-del-rol-de-instan.png) | Obtención de credenciales temporales del rol de instancia desde IMDS. | Sí |
| 19 | 43 | [`19-p43-exportaci-n-y-validaci-n-de-las-credenciales-del-rol-e.png`](01-ataques/modulo-2/03-ecs-breakout-instance-metadata/evidencias/19-p43-exportaci-n-y-validaci-n-de-las-credenciales-del-rol-e.png) | Exportación y validación de las credenciales del rol ecs-instance-role. | Sí |

## 02-defensa/01-amazon-macie

| # | Página | Archivo | Descripción | Saneada |
|---:|---:|---|---|---|
| 1 | 44 | [`01-p44-lectura-del-manual-defensivo-correspondiente-a-amazon.png`](02-defensa/01-amazon-macie/evidencias/01-p44-lectura-del-manual-defensivo-correspondiente-a-amazon.png) | Lectura del manual defensivo correspondiente a Amazon Macie. | No |
| 2 | 44 | [`02-p44-b-squeda-y-acceso-al-servicio-amazon-macie-desde-la-co.png`](02-defensa/01-amazon-macie/evidencias/02-p44-b-squeda-y-acceso-al-servicio-amazon-macie-desde-la-co.png) | Búsqueda y acceso al servicio Amazon Macie desde la consola. | No |
| 3 | 44 | [`03-p44-inicio-de-la-configuraci-n-del-servicio-para-analizar.png`](02-defensa/01-amazon-macie/evidencias/03-p44-inicio-de-la-configuraci-n-del-servicio-para-analizar.png) | Inicio de la configuración del servicio para analizar los recursos S3. | No |
| 4 | 45 | [`04-p45-creaci-n-de-un-trabajo-de-descubrimiento-para-analizar.png`](02-defensa/01-amazon-macie/evidencias/04-p45-creaci-n-de-un-trabajo-de-descubrimiento-para-analizar.png) | Creación de un trabajo de descubrimiento para analizar buckets públicos. | No |
| 5 | 45 | [`05-p45-selecci-n-de-los-buckets-incluidos-en-el-an-lisis.png`](02-defensa/01-amazon-macie/evidencias/05-p45-selecci-n-de-los-buckets-incluidos-en-el-an-lisis.png) | Selección de los buckets incluidos en el análisis. | No |
| 6 | 45 | [`06-p45-elecci-n-de-una-configuraci-n-personalizada-para-el-tr.png`](02-defensa/01-amazon-macie/evidencias/06-p45-elecci-n-de-una-configuraci-n-personalizada-para-el-tr.png) | Elección de una configuración personalizada para el trabajo. | No |
| 7 | 46 | [`07-p46-selecci-n-de-categor-as-relacionadas-con-credenciales.png`](02-defensa/01-amazon-macie/evidencias/07-p46-selecci-n-de-categor-as-relacionadas-con-credenciales.png) | Selección de categorías relacionadas con credenciales dentro de los identificadores de datos. | No |
| 8 | 46 | [`08-p46-revisi-n-final-y-env-o-del-trabajo-de-clasificaci-n-de.png`](02-defensa/01-amazon-macie/evidencias/08-p46-revisi-n-final-y-env-o-del-trabajo-de-clasificaci-n-de.png) | Revisión final y envío del trabajo de clasificación de datos. | No |
| 9 | 47 | [`09-p47-revisi-n-de-los-hallazgos-generados-por-amazon-macie.png`](02-defensa/01-amazon-macie/evidencias/09-p47-revisi-n-de-los-hallazgos-generados-por-amazon-macie.png) | Revisión de los hallazgos generados por Amazon Macie. | No |
| 10 | 47 | [`10-p47-prueba-de-acceso-p-blico-al-archivo-sensible-bob-pem.png`](02-defensa/01-amazon-macie/evidencias/10-p47-prueba-de-acceso-p-blico-al-archivo-sensible-bob-pem.png) | Prueba de acceso público al archivo sensible bob.pem. | No |
| 11 | 47 | [`11-p47-descarga-satisfactoria-que-confirm-la-exposici-n-del-a.png`](02-defensa/01-amazon-macie/evidencias/11-p47-descarga-satisfactoria-que-confirm-la-exposici-n-del-a.png) | Descarga satisfactoria que confirmó la exposición del archivo. | No |
| 12 | 48 | [`12-p48-navegaci-n-por-el-bucket-s3-hasta-localizar-el-archivo.png`](02-defensa/01-amazon-macie/evidencias/12-p48-navegaci-n-por-el-bucket-s3-hasta-localizar-el-archivo.png) | Navegación por el bucket S3 hasta localizar el archivo sensible. | No |
| 13 | 48 | [`13-p48-edici-n-de-la-acl-para-eliminar-el-permiso-p-blico-de.png`](02-defensa/01-amazon-macie/evidencias/13-p48-edici-n-de-la-acl-para-eliminar-el-permiso-p-blico-de.png) | Edición de la ACL para eliminar el permiso público de lectura. | No |
| 14 | 49 | [`14-p49-revisi-n-de-la-pol-tica-del-bucket-que-manten-a-permis.png`](02-defensa/01-amazon-macie/evidencias/14-p49-revisi-n-de-la-pol-tica-del-bucket-que-manten-a-permis.png) | Revisión de la política del bucket que mantenía permisos demasiado amplios. | No |
| 15 | 49 | [`15-p49-obtenci-n-del-arn-del-rol-aws-goat-role-que-requiere-a.png`](02-defensa/01-amazon-macie/evidencias/15-p49-obtenci-n-del-arn-del-rol-aws-goat-role-que-requiere-a.png) | Obtención del ARN del rol AWS_GOAT_ROLE que requiere acceso legítimo. | No |
| 16 | 50 | [`16-p50-restricci-n-de-la-pol-tica-del-bucket-al-principal-aut.png`](02-defensa/01-amazon-macie/evidencias/16-p50-restricci-n-de-la-pol-tica-del-bucket-al-principal-aut.png) | Restricción de la política del bucket al principal autorizado. | No |
| 17 | 50 | [`17-p50-nueva-prueba-de-descarga-bloqueada-con-accessdenied-co.png`](02-defensa/01-amazon-macie/evidencias/17-p50-nueva-prueba-de-descarga-bloqueada-con-accessdenied-co.png) | Nueva prueba de descarga bloqueada con AccessDenied, confirmando la mitigación. | No |

## 02-defensa/02-iam-access-analyzer

| # | Página | Archivo | Descripción | Saneada |
|---:|---:|---|---|---|
| 1 | 51 | [`01-p51-acceso-al-servicio-iam-desde-la-consola-de-aws.png`](02-defensa/02-iam-access-analyzer/evidencias/01-p51-acceso-al-servicio-iam-desde-la-consola-de-aws.png) | Acceso al servicio IAM desde la consola de AWS. | No |
| 2 | 51 | [`02-p51-selecci-n-del-an-lisis-de-recursos-con-acceso-externo.png`](02-defensa/02-iam-access-analyzer/evidencias/02-p51-selecci-n-del-an-lisis-de-recursos-con-acceso-externo.png) | Selección del análisis de recursos con acceso externo. | No |
| 3 | 51 | [`03-p51-creaci-n-del-analizador-para-revisar-los-recursos-de-l.png`](02-defensa/02-iam-access-analyzer/evidencias/03-p51-creaci-n-del-analizador-para-revisar-los-recursos-de-l.png) | Creación del analizador para revisar los recursos de la cuenta. | No |
| 4 | 52 | [`04-p52-hallazgo-activo-relacionado-con-acceso-p-blico-de-list.png`](02-defensa/02-iam-access-analyzer/evidencias/04-p52-hallazgo-activo-relacionado-con-acceso-p-blico-de-list.png) | Hallazgo activo relacionado con acceso público de listado sobre un bucket S3. | No |
| 5 | 52 | [`05-p52-detalle-del-hallazgo-y-acciones-s3-listbucket-identifi.png`](02-defensa/02-iam-access-analyzer/evidencias/05-p52-detalle-del-hallazgo-y-acciones-s3-listbucket-identifi.png) | Detalle del hallazgo y acciones s3:ListBucket identificadas. | No |
| 6 | 52 | [`06-p52-acceso-a-la-configuraci-n-de-permisos-del-bucket-afect.png`](02-defensa/02-iam-access-analyzer/evidencias/06-p52-acceso-a-la-configuraci-n-de-permisos-del-bucket-afect.png) | Acceso a la configuración de permisos del bucket afectado. | No |
| 7 | 53 | [`07-p53-pol-tica-inicial-con-permisos-s3-listbucket-y-s3-getob.png`](02-defensa/02-iam-access-analyzer/evidencias/07-p53-pol-tica-inicial-con-permisos-s3-listbucket-y-s3-getob.png) | Política inicial con permisos s3:ListBucket y s3:GetObject. | No |
| 8 | 53 | [`08-p53-pol-tica-corregida-conservando-nicamente-s3-getobject.png`](02-defensa/02-iam-access-analyzer/evidencias/08-p53-pol-tica-corregida-conservando-nicamente-s3-getobject.png) | Política corregida conservando únicamente s3:GetObject. | No |
| 9 | 54 | [`09-p54-reescaneo-que-cambi-el-estado-del-hallazgo-a-resuelto.png`](02-defensa/02-iam-access-analyzer/evidencias/09-p54-reescaneo-que-cambi-el-estado-del-hallazgo-a-resuelto.png) | Reescaneo que cambió el estado del hallazgo a Resuelto. | No |
| 10 | 54 | [`10-p54-revisi-n-de-un-segundo-hallazgo-de-acceso-p-blico-de-l.png`](02-defensa/02-iam-access-analyzer/evidencias/10-p54-revisi-n-de-un-segundo-hallazgo-de-acceso-p-blico-de-l.png) | Revisión de un segundo hallazgo de acceso público de lectura. | No |
| 11 | 54 | [`11-p54-selecci-n-de-la-opci-n-archivar-para-un-acceso-conside.png`](02-defensa/02-iam-access-analyzer/evidencias/11-p54-selecci-n-de-la-opci-n-archivar-para-un-acceso-conside.png) | Selección de la opción Archivar para un acceso considerado intencionado. | No |
| 12 | 55 | [`12-p55-confirmaci-n-del-estado-archivado-para-el-acceso-p-bli.png`](02-defensa/02-iam-access-analyzer/evidencias/12-p55-confirmaci-n-del-estado-archivado-para-el-acceso-p-bli.png) | Confirmación del estado Archivado para el acceso público requerido. | No |
| 13 | 55 | [`13-p55-prueba-final-que-bloque-el-listado-p-blico-del-bucket.png`](02-defensa/02-iam-access-analyzer/evidencias/13-p55-prueba-final-que-bloque-el-listado-p-blico-del-bucket.png) | Prueba final que bloqueó el listado público del bucket con AccessDenied. | No |
