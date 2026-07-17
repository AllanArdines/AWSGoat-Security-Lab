# Matriz de hallazgos y controles

[Volver al inicio](README.md)

| Fase | Hallazgo | Activo afectado | Consecuencia demostrada | Control principal |
|---|---|---|---|---|
| Módulo 1 | Reflected XSS | Buscador web | Ejecución de JavaScript en el navegador | Codificación de salida y CSP |
| Módulo 1 | SQL Injection | API de usuarios | Exposición de registros | Consultas parametrizadas |
| Módulo 1 | IDOR | Cambio de contraseña | Modificación de otra cuenta | Autorización a nivel de objeto |
| Módulo 1 | Sensitive Data Exposure | Endpoint `/v1/dump` | Datos accesibles sin autorización | Autenticación y eliminación de endpoints de depuración |
| Módulo 2 | SQL Injection | Login de nómina | Bypass de autenticación y selección de cuentas | Parametrización y MFA |
| Módulo 2 | File Upload | Formulario Payslips | Ejecución dentro del contenedor | Validación de archivos y almacenamiento no ejecutable |
| Módulo 2 | Permisos del rol de tarea | ECS / Secrets Manager | Lectura de secreto RDS | Mínimo privilegio y políticas por secreto |
| Módulo 2 | Sudoers inseguro | Contenedor ECS | Escalada de www-data a root | Retirar NOPASSWD sobre Vim |
| Módulo 2 | CAP_SYS_PTRACE | Contenedor / host | Escape hacia EC2 | Eliminar capacidades Linux innecesarias |
| Módulo 2 | Acceso a IMDS | Instancia EC2 | Obtención del rol de instancia | IMDSv2 y rol mínimo |
| Defensa | Archivo sensible público | Amazon S3 | Descarga de `bob.pem` | Macie, ACL privada y política restringida |
| Defensa | Listado público de bucket | Amazon S3 | Enumeración de objetos | Access Analyzer y eliminación de `s3:ListBucket` |
