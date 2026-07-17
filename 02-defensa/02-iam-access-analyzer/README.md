# Mitigación 2 - AWS IAM Access Analyzer

[Volver a la fase defensiva](../README.md)

## Objetivo

Identificar recursos compartidos fuera de la zona de confianza de la cuenta y corregir accesos públicos no intencionados sin eliminar permisos necesarios para la aplicación.

## Proceso realizado

1. Se accedió a IAM y se creó un analizador de **acceso externo**.
2. El analizador detectó un bucket S3 con nivel de acceso **List** para entidades públicas.
3. El detalle relacionó el hallazgo con acciones como `s3:ListBucket`.
4. Se abrió la configuración del bucket y se revisó su política.
5. La política permitía `s3:ListBucket` y `s3:GetObject`.
6. Se eliminó `s3:ListBucket`, porque revelar el listado no era necesario, y se conservó `s3:GetObject`, requerido para servir los objetos de la aplicación.
7. Después del reescaneo, el hallazgo cambió a **Resuelto**.
8. Otro hallazgo correspondía al acceso público de lectura que la aplicación necesitaba. Este hallazgo fue archivado como acceso intencionado.
9. Finalmente se consultó la raíz del bucket y se obtuvo `AccessDenied`, validando que el listado público estaba bloqueado.

## Resuelto frente a archivado

- **Resuelto:** el acceso externo dejó de existir después de modificar la política.
- **Archivado:** el acceso continúa existiendo, pero fue revisado y considerado intencionado para el funcionamiento del recurso.

Archivar no corrige una vulnerabilidad por sí mismo. Solo es apropiado cuando el acceso está justificado y documentado.

## Resultado

El permiso de listado no intencionado fue eliminado sin interrumpir la lectura de objetos requerida por la aplicación.

## Recomendaciones adicionales

- Aplicar mínimo privilegio a las políticas de buckets.
- Revisar periódicamente hallazgos activos y archivados.
- Crear reglas de archivo solo para patrones previamente aprobados.
- Complementar Access Analyzer con S3 Block Public Access, AWS Config y CloudTrail.

## Evidencias

### Evidencia 01

Acceso al servicio IAM desde la consola de AWS.

![Acceso al servicio IAM desde la consola de AWS.](evidencias/01-p51-acceso-al-servicio-iam-desde-la-consola-de-aws.png)

### Evidencia 02

Selección del análisis de recursos con acceso externo.

![Selección del análisis de recursos con acceso externo.](evidencias/02-p51-selecci-n-del-an-lisis-de-recursos-con-acceso-externo.png)

### Evidencia 03

Creación del analizador para revisar los recursos de la cuenta.

![Creación del analizador para revisar los recursos de la cuenta.](evidencias/03-p51-creaci-n-del-analizador-para-revisar-los-recursos-de-l.png)

### Evidencia 04

Hallazgo activo relacionado con acceso público de listado sobre un bucket S3.

![Hallazgo activo relacionado con acceso público de listado sobre un bucket S3.](evidencias/04-p52-hallazgo-activo-relacionado-con-acceso-p-blico-de-list.png)

### Evidencia 05

Detalle del hallazgo y acciones s3:ListBucket identificadas.

![Detalle del hallazgo y acciones s3:ListBucket identificadas.](evidencias/05-p52-detalle-del-hallazgo-y-acciones-s3-listbucket-identifi.png)

### Evidencia 06

Acceso a la configuración de permisos del bucket afectado.

![Acceso a la configuración de permisos del bucket afectado.](evidencias/06-p52-acceso-a-la-configuraci-n-de-permisos-del-bucket-afect.png)

### Evidencia 07

Política inicial con permisos s3:ListBucket y s3:GetObject.

![Política inicial con permisos s3:ListBucket y s3:GetObject.](evidencias/07-p53-pol-tica-inicial-con-permisos-s3-listbucket-y-s3-getob.png)

### Evidencia 08

Política corregida conservando únicamente s3:GetObject.

![Política corregida conservando únicamente s3:GetObject.](evidencias/08-p53-pol-tica-corregida-conservando-nicamente-s3-getobject.png)

### Evidencia 09

Reescaneo que cambió el estado del hallazgo a Resuelto.

![Reescaneo que cambió el estado del hallazgo a Resuelto.](evidencias/09-p54-reescaneo-que-cambi-el-estado-del-hallazgo-a-resuelto.png)

### Evidencia 10

Revisión de un segundo hallazgo de acceso público de lectura.

![Revisión de un segundo hallazgo de acceso público de lectura.](evidencias/10-p54-revisi-n-de-un-segundo-hallazgo-de-acceso-p-blico-de-l.png)

### Evidencia 11

Selección de la opción Archivar para un acceso considerado intencionado.

![Selección de la opción Archivar para un acceso considerado intencionado.](evidencias/11-p54-selecci-n-de-la-opci-n-archivar-para-un-acceso-conside.png)

### Evidencia 12

Confirmación del estado Archivado para el acceso público requerido.

![Confirmación del estado Archivado para el acceso público requerido.](evidencias/12-p55-confirmaci-n-del-estado-archivado-para-el-acceso-p-bli.png)

### Evidencia 13

Prueba final que bloqueó el listado público del bucket con AccessDenied.

![Prueba final que bloqueó el listado público del bucket con AccessDenied.](evidencias/13-p55-prueba-final-que-bloque-el-listado-p-blico-del-bucket.png)
