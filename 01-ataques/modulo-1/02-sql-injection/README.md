# Módulo 1 - SQL Injection

[Volver al módulo 1](../README.md)

## Objetivo

Determinar si la búsqueda de usuarios construía consultas SQL a partir de valores controlados por el cliente.

## Proceso realizado

1. Desde las herramientas de desarrollo se identificó que la solicitud enviaba `value` y `authLevel`.
2. Se activó la interceptación en Burp Suite y se capturó la solicitud `POST`.
3. La petición se envió a **Burp Repeater** para repetirla y modificarla sin utilizar nuevamente la interfaz.
4. Se introdujo una condición lógica siempre verdadera en ambos parámetros:

```text
hello' or '1'='1
```

5. La solicitud modificada fue enviada al backend y la respuesta devolvió registros de usuarios que no correspondían a una búsqueda legítima.

## Resultado

La entrada llegó a la consulta SQL sin parametrización suficiente, permitiendo alterar su lógica y obtener información de otros usuarios.

## Impacto

La vulnerabilidad afectó la confidencialidad de los datos y podría facilitar enumeración de usuarios, acceso a información personal o manipulación adicional de la base de datos según los privilegios de la cuenta utilizada por la aplicación.

## Mitigación recomendada

- Utilizar consultas preparadas o parametrizadas.
- Validar el tipo, formato y longitud de cada parámetro en el servidor.
- Reducir los permisos de la identidad utilizada para consultar la base de datos.
- Evitar devolver campos sensibles que no sean necesarios para la función solicitada.

## Evidencias

### Evidencia 01

Identificación de los parámetros value y authLevel en la solicitud de búsqueda.

![Identificación de los parámetros value y authLevel en la solicitud de búsqueda.](evidencias/01-p09-identificaci-n-de-los-par-metros-value-y-authlevel-en.png)

### Evidencia 02

Intercepción de la solicitud POST enviada al endpoint de búsqueda de usuarios. *(contenido sensible ocultado para publicación)*

![Intercepción de la solicitud POST enviada al endpoint de búsqueda de usuarios.](evidencias/02-p10-intercepci-n-de-la-solicitud-post-enviada-al-endpoint.png)

### Evidencia 03

Envío de la solicitud capturada a Burp Repeater para modificarla manualmente. *(contenido sensible ocultado para publicación)*

![Envío de la solicitud capturada a Burp Repeater para modificarla manualmente.](evidencias/03-p10-env-o-de-la-solicitud-capturada-a-burp-repeater-para-m.png)

### Evidencia 04

Inserción de una condición siempre verdadera en los parámetros de la consulta. *(contenido sensible ocultado para publicación)*

![Inserción de una condición siempre verdadera en los parámetros de la consulta.](evidencias/04-p11-inserci-n-de-una-condici-n-siempre-verdadera-en-los-pa.png)

### Evidencia 05

Respuesta satisfactoria que devolvió información de múltiples usuarios. *(contenido sensible ocultado para publicación)*

![Respuesta satisfactoria que devolvió información de múltiples usuarios.](evidencias/05-p11-respuesta-satisfactoria-que-devolvi-informaci-n-de-m-l.png)
