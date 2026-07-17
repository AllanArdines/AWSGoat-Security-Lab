# Módulo 1 - Insecure Direct Object Reference (IDOR)

[Volver al módulo 1](../README.md)

## Objetivo

Comprobar si el backend validaba que el usuario autenticado fuera propietario del identificador enviado durante un cambio de contraseña.

## Proceso realizado

1. Se inició sesión con una cuenta válida y se abrió la sección de perfil.
2. Se generó una solicitud legítima de cambio de contraseña para identificar su estructura.
3. Burp Suite interceptó la petición y mostró un cuerpo con el identificador del usuario, la nueva contraseña y su confirmación.
4. La solicitud se trasladó a Repeater. Un identificador inexistente produjo un error, confirmando que el backend utilizaba directamente ese valor.
5. Se reemplazó el identificador original por `1` y se repitió la solicitud.
6. La respuesta `200 OK` indicó que la contraseña de la cuenta objetivo fue cambiada.
7. Se consultaron los datos disponibles para asociar el identificador con un correo y se validó el acceso a la cuenta modificada.

## Resultado

El servidor autorizó la operación basándose en el identificador proporcionado por el cliente y no en la identidad de la sesión. Esto permitió modificar una cuenta distinta.

## Impacto

La vulnerabilidad permitía apropiación de cuentas, pérdida de integridad de credenciales y acceso no autorizado a información y funciones de otros usuarios.

## Mitigación recomendada

- Obtener el identificador del usuario desde el token o la sesión autenticada.
- Verificar autorización a nivel de objeto antes de ejecutar cada operación.
- Solicitar la contraseña actual o un segundo factor para cambios sensibles.
- Registrar y alertar modificaciones de credenciales anómalas.

## Evidencias

### Evidencia 01

Acceso inicial al panel con una cuenta de usuario autenticada.

![Acceso inicial al panel con una cuenta de usuario autenticada.](evidencias/01-p12-acceso-inicial-al-panel-con-una-cuenta-de-usuario-aute.png)

### Evidencia 02

Generación de una solicitud legítima de cambio de contraseña desde el perfil. *(contenido sensible ocultado para publicación)*

![Generación de una solicitud legítima de cambio de contraseña desde el perfil.](evidencias/02-p12-generaci-n-de-una-solicitud-leg-tima-de-cambio-de-cont.png)

### Evidencia 03

Activación de la interceptación para capturar la solicitud de cambio de contraseña.

![Activación de la interceptación para capturar la solicitud de cambio de contraseña.](evidencias/03-p13-activaci-n-de-la-interceptaci-n-para-capturar-la-solic.png)

### Evidencia 04

Solicitud capturada con el identificador del usuario autenticado y la nueva contraseña. *(contenido sensible ocultado para publicación)*

![Solicitud capturada con el identificador del usuario autenticado y la nueva contraseña.](evidencias/04-p13-solicitud-capturada-con-el-identificador-del-usuario-a.png)

### Evidencia 05

Respuesta de error obtenida al utilizar un identificador inexistente.

![Respuesta de error obtenida al utilizar un identificador inexistente.](evidencias/05-p14-respuesta-de-error-obtenida-al-utilizar-un-identificad.png)

### Evidencia 06

Modificación del parámetro id para apuntar al usuario con identificador 1. *(contenido sensible ocultado para publicación)*

![Modificación del parámetro id para apuntar al usuario con identificador 1.](evidencias/06-p14-modificaci-n-del-par-metro-id-para-apuntar-al-usuario.png)

### Evidencia 07

Confirmación HTTP 200 del cambio de contraseña aplicado a otra cuenta.

![Confirmación HTTP 200 del cambio de contraseña aplicado a otra cuenta.](evidencias/07-p15-confirmaci-n-http-200-del-cambio-de-contrase-a-aplicad.png)

### Evidencia 08

Consulta de usuarios utilizada para identificar la cuenta asociada al id 1. *(contenido sensible ocultado para publicación)*

![Consulta de usuarios utilizada para identificar la cuenta asociada al id 1.](evidencias/08-p15-consulta-de-usuarios-utilizada-para-identificar-la-cue.png)

### Evidencia 09

Inicio de sesión con las credenciales modificadas de la cuenta objetivo. *(contenido sensible ocultado para publicación)*

![Inicio de sesión con las credenciales modificadas de la cuenta objetivo.](evidencias/09-p16-inicio-de-sesi-n-con-las-credenciales-modificadas-de-l.png)

### Evidencia 10

Comprobación del acceso exitoso al perfil perteneciente a otro usuario. *(contenido sensible ocultado para publicación)*

![Comprobación del acceso exitoso al perfil perteneciente a otro usuario.](evidencias/10-p16-comprobaci-n-del-acceso-exitoso-al-perfil-pertenecient.png)
