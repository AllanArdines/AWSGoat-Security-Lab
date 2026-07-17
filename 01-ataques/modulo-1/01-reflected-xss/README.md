# Módulo 1 - Reflected XSS

[Volver al módulo 1](../README.md)

## Objetivo

Comprobar si el campo de búsqueda refleja entradas sin una codificación adecuada y permite ejecutar contenido JavaScript en el navegador.

## Proceso realizado

1. Se efectuó una búsqueda normal con `test` para establecer el comportamiento esperado.
2. Se probó el payload `<script>alert('1')</script>`. La alerta no se ejecutó, por lo que se evaluó una variante sin etiqueta `script`.
3. Se utilizó una etiqueta de imagen con el atributo `onerror`. Al fallar la carga del recurso, el navegador ejecutó la función indicada y presentó la alerta.

## Resultado

La aplicación fue vulnerable a **XSS reflejado** porque incorporó la entrada del usuario al contenido generado sin neutralizar atributos de evento HTML.

## Impacto

Un atacante podría ejecutar código en el contexto del navegador de otro usuario, manipular la página, capturar información accesible desde el cliente o realizar acciones con la sesión activa.

## Mitigación recomendada

- Codificar la salida según el contexto HTML.
- Validar entradas en el servidor y no depender únicamente del navegador.
- Evitar insertar contenido mediante APIs inseguras como `innerHTML`.
- Aplicar una política CSP restrictiva como capa adicional.

## Evidencias

### Evidencia 01

Búsqueda normal utilizada como línea base para comprobar el campo de entrada.

![Búsqueda normal utilizada como línea base para comprobar el campo de entrada.](evidencias/01-p08-b-squeda-normal-utilizada-como-l-nea-base-para-comprob.png)

### Evidencia 02

Prueba inicial con una etiqueta script que no produjo la alerta esperada.

![Prueba inicial con una etiqueta script que no produjo la alerta esperada.](evidencias/02-p08-prueba-inicial-con-una-etiqueta-script-que-no-produjo.png)

### Evidencia 03

Ejecución de una carga basada en onerror, confirmando el XSS reflejado.

![Ejecución de una carga basada en onerror, confirmando el XSS reflejado.](evidencias/03-p09-ejecuci-n-de-una-carga-basada-en-onerror-confirmando-e.png)
