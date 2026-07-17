# Consideraciones de seguridad para la publicación

[Volver al inicio](README.md)

Este repositorio fue preparado para publicación pública. Por ello:

- Se ocultaron claves de acceso, secretos, tokens de sesión, cookies y credenciales temporales.
- Se ocultaron direcciones, teléfonos, correos y otros datos personales mostrados por el laboratorio.
- No se incluyeron archivos `.pem`, estados de Terraform ni configuraciones locales de AWS.
- No se incluyó el PDF original porque contenía valores sensibles dentro de varias capturas.
- Las direcciones, identificadores y nombres que permanecen visibles forman parte del contexto técnico del laboratorio; antes de publicar se recomienda una revisión visual final.

## Archivos que nunca deben publicarse

```text
*.pem
*.key
*.tfstate
*.tfstate.*
.terraform/
.aws/
.env
credentials
secrets.*
```

Las credenciales temporales del laboratorio deben considerarse comprometidas y revocarse o dejarse expirar antes de compartir cualquier material.
