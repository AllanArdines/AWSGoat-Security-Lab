# Fase defensiva

[Volver al inicio](../README.md)

La fase defensiva se dividió en dos métodos independientes. Cada uno aborda una parte diferente del riesgo en Amazon S3.

## Método 1 - Amazon Macie

[Consultar procedimiento](01-amazon-macie/README.md)

Macie se utilizó para **descubrir contenido sensible** dentro de S3. El trabajo detectó un archivo de llave privada accesible públicamente. La mitigación consistió en retirar la lectura pública y restringir la política del bucket a un rol autorizado.

## Método 2 - AWS IAM Access Analyzer

[Consultar procedimiento](02-iam-access-analyzer/README.md)

Access Analyzer se utilizó para **analizar políticas y relaciones de confianza**. Detectó un acceso público de listado no intencionado. La mitigación eliminó `s3:ListBucket`, conservó el acceso de lectura requerido por la aplicación y clasificó el hallazgo intencionado como archivado.

## Diferencia entre ambos métodos

| Control | Qué analiza | Hallazgo principal | Acción aplicada |
|---|---|---|---|
| Amazon Macie | Contenido almacenado y datos sensibles | Archivo de llave privada en S3 | Retirar acceso público y limitar principal |
| IAM Access Analyzer | Políticas de recursos y acceso externo | Permiso público `s3:ListBucket` | Eliminar listado y reescanear |

Macie responde principalmente a **qué información sensible existe y dónde está**, mientras que Access Analyzer responde a **quién puede acceder a un recurso debido a sus políticas**.
