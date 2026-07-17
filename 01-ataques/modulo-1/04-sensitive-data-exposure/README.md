# Módulo 1 - Sensitive Data Exposure

[Volver al módulo 1](../README.md)

## Objetivo

Utilizar OWASP ZAP para descubrir endpoints no enlazados desde la interfaz y comprobar si alguno exponía información sin autenticación.

## Proceso realizado

1. Las herramientas de red del navegador permitieron identificar el endpoint `/v1/list-posts`.
2. La solicitud fue trasladada a OWASP ZAP y se definió el nombre del endpoint como posición de fuzzing.
3. Se agregó una lista de palabras que incluía nombres de rutas comunes del laboratorio.
4. La mayoría de las pruebas devolvió `403 Forbidden`; sin embargo, el valor `dump` produjo `200 OK`.
5. Se abrió `/v1/dump` directamente y se comprobó que devolvía registros sensibles sin solicitar autorización.

## Resultado

Se descubrió un endpoint accesible públicamente que exponía información de usuarios. En las evidencias públicas se ocultó el contenido personal, pero se conserva la respuesta y el flujo que demuestran el hallazgo.

## Impacto

La exposición podía facilitar robo de información, ataques dirigidos, reutilización de credenciales, ingeniería social y encadenamiento con otras vulnerabilidades.

## Mitigación recomendada

- Exigir autenticación y autorización en todos los endpoints sensibles.
- Mantener inventario de rutas y eliminar funciones de depuración antes del despliegue.
- Aplicar esquemas de respuesta que excluyan secretos, contraseñas y datos innecesarios.
- Supervisar intentos de enumeración y fuzzing sobre API Gateway.

## Evidencias

### Evidencia 01

Localización del endpoint /v1/list-posts mediante las solicitudes de red.

![Localización del endpoint /v1/list-posts mediante las solicitudes de red.](evidencias/01-p17-localizaci-n-del-endpoint-v1-list-posts-mediante-las-s.png)

### Evidencia 02

Carga del endpoint en OWASP ZAP para preparar el proceso de fuzzing.

![Carga del endpoint en OWASP ZAP para preparar el proceso de fuzzing.](evidencias/02-p17-carga-del-endpoint-en-owasp-zap-para-preparar-el-proce.png)

### Evidencia 03

Selección de una lista de palabras como conjunto de cargas para descubrir rutas.

![Selección de una lista de palabras como conjunto de cargas para descubrir rutas.](evidencias/03-p18-selecci-n-de-una-lista-de-palabras-como-conjunto-de-ca.png)

### Evidencia 04

Definición del nombre del endpoint como posición de reemplazo del fuzzer.

![Definición del nombre del endpoint como posición de reemplazo del fuzzer.](evidencias/04-p18-definici-n-del-nombre-del-endpoint-como-posici-n-de-re.png)

### Evidencia 05

Resultado del fuzzing: /dump respondió 200 OK y las demás rutas fueron rechazadas.

![Resultado del fuzzing: /dump respondió 200 OK y las demás rutas fueron rechazadas.](evidencias/05-p18-resultado-del-fuzzing-dump-respondi-200-ok-y-las-dem-s.png)

### Evidencia 06

Acceso directo a /v1/dump, demostrando la exposición de datos sin autorización. *(contenido sensible ocultado para publicación)*

![Acceso directo a /v1/dump, demostrando la exposición de datos sin autorización.](evidencias/06-p19-acceso-directo-a-v1-dump-demostrando-la-exposici-n-de.png)
