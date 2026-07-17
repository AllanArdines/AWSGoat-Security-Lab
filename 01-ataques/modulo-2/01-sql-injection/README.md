# Módulo 2 - SQL Injection

[Volver al módulo 2](../README.md)

## Objetivo

Evaluar el formulario de inicio de sesión del portal de nómina y comprobar si era posible omitir la autenticación manipulando el parámetro de correo.

## Proceso realizado

1. Se revisó el manual del reto y se abrió la URL generada por Terraform.
2. El navegador impedía enviar el payload porque el campo estaba definido como `type="email"` y exigía un formato con `@`.
3. Desde la consola del navegador se modificó temporalmente el tipo del campo:

```javascript
document.querySelector('input[type="email"]').type = "text";
```

4. Se introdujo una condición SQL verdadera y se accedió a la cuenta de Mark Huston sin conocer su contraseña.
5. Se repitió la técnica con variantes que alteraban el conjunto o el orden de resultados, lo que permitió iniciar sesión como Alice White, Jasmine y finalmente una cuenta con mayores privilegios.

## Resultado

La consulta de autenticación aceptaba datos no parametrizados y la aplicación utilizaba el primer registro devuelto para establecer la sesión. Las variantes de `LIMIT` y `ORDER BY` demostraron que era posible influir en la cuenta seleccionada.

## Impacto

El fallo permitió un bypass completo de autenticación y acceso a funciones de diferentes perfiles, incluyendo cuentas administrativas. Esto habilitó la siguiente fase de la cadena de ataque.

## Mitigación recomendada

- Utilizar consultas parametrizadas para correo y contraseña.
- Aplicar hash seguro y comparación de contraseña independiente de la consulta de usuario.
- No confiar en validaciones HTML del lado del cliente.
- Implementar MFA y controles de detección sobre intentos de autenticación anómalos.

## Evidencias

### Evidencia 01

Lectura del manual correspondiente al reto de SQL Injection del módulo 2.

![Lectura del manual correspondiente al reto de SQL Injection del módulo 2.](evidencias/01-p20-lectura-del-manual-correspondiente-al-reto-de-sql-inje.png)

### Evidencia 02

Acceso al formulario de autenticación del portal de nómina.

![Acceso al formulario de autenticación del portal de nómina.](evidencias/02-p20-acceso-al-formulario-de-autenticaci-n-del-portal-de-n.png)

### Evidencia 03

Validación del navegador que impedía utilizar el payload por el tipo email.

![Validación del navegador que impedía utilizar el payload por el tipo email.](evidencias/03-p21-validaci-n-del-navegador-que-imped-a-utilizar-el-paylo.png)

### Evidencia 04

Cambio temporal del tipo de campo de email a texto desde las herramientas de desarrollo.

![Cambio temporal del tipo de campo de email a texto desde las herramientas de desarrollo.](evidencias/04-p21-cambio-temporal-del-tipo-de-campo-de-email-a-texto-des.png)

### Evidencia 05

Inyección SQL utilizada para omitir la validación de credenciales.

![Inyección SQL utilizada para omitir la validación de credenciales.](evidencias/05-p22-inyecci-n-sql-utilizada-para-omitir-la-validaci-n-de-c.png)

### Evidencia 06

Acceso a la cuenta de Mark Huston sin conocer su contraseña.

![Acceso a la cuenta de Mark Huston sin conocer su contraseña.](evidencias/06-p22-acceso-a-la-cuenta-de-mark-huston-sin-conocer-su-contr.png)

### Evidencia 07

Payload con LIMIT 4 para alterar el registro seleccionado por la consulta.

![Payload con LIMIT 4 para alterar el registro seleccionado por la consulta.](evidencias/07-p23-payload-con-limit-4-para-alterar-el-registro-seleccion.png)

### Evidencia 08

Acceso obtenido a la cuenta de Alice White mediante la selección del registro.

![Acceso obtenido a la cuenta de Alice White mediante la selección del registro.](evidencias/08-p23-acceso-obtenido-a-la-cuenta-de-alice-white-mediante-la.png)

### Evidencia 09

Payload con LIMIT 3 utilizado desde el formulario de autenticación.

![Payload con LIMIT 3 utilizado desde el formulario de autenticación.](evidencias/09-p24-payload-con-limit-3-utilizado-desde-el-formulario-de-a.png)

### Evidencia 10

Acceso obtenido a la cuenta de Jasmine mediante el registro seleccionado.

![Acceso obtenido a la cuenta de Jasmine mediante el registro seleccionado.](evidencias/10-p24-acceso-obtenido-a-la-cuenta-de-jasmine-mediante-el-reg.png)

### Evidencia 11

Inyección con ORDER BY id DESC para priorizar el usuario con mayor identificador.

![Inyección con ORDER BY id DESC para priorizar el usuario con mayor identificador.](evidencias/11-p25-inyecci-n-con-order-by-id-desc-para-priorizar-el-usuar.png)

### Evidencia 12

Acceso a una cuenta con privilegios elevados debido al orden de la consulta.

![Acceso a una cuenta con privilegios elevados debido al orden de la consulta.](evidencias/12-p25-acceso-a-una-cuenta-con-privilegios-elevados-debido-al.png)
