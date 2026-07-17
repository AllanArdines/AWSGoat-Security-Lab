# Conclusiones

[Volver al inicio](README.md)

El laboratorio demostró que la seguridad de una aplicación en la nube no depende de un único servicio. Un fallo en el frontend o en una API puede convertirse en el primer paso de una cadena que alcance bases de datos, contenedores, secretos, instancias y roles IAM.

En el módulo 1 se verificaron problemas de validación, construcción insegura de consultas, autorización insuficiente y exposición de información. En el módulo 2, el bypass de autenticación permitió acceder a funciones administrativas; la carga de archivos produjo ejecución en ECS; las variables y endpoints de metadatos entregaron credenciales temporales; y una combinación de sudoers inseguro con `CAP_SYS_PTRACE` permitió escapar hacia la instancia EC2.

La fase defensiva mostró dos enfoques complementarios. Amazon Macie permitió localizar contenido sensible almacenado en S3, mientras que IAM Access Analyzer permitió identificar acceso externo derivado de políticas. La eliminación de permisos públicos y la restricción a principales concretos redujeron la exposición sin eliminar las funciones que la aplicación necesitaba.

La principal lección es que los controles deben aplicarse en varias capas: validación y autorización en la aplicación, identidades con mínimo privilegio, endurecimiento de contenedores, protección de IMDS, gestión segura de secretos y revisión continua de políticas y datos almacenados.
