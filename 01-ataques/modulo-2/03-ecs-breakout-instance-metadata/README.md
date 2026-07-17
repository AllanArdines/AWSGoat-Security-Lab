# Módulo 2 - ECS Breakout and Instance Metadata

[Volver al módulo 2](../README.md)

## Objetivo

Escalar privilegios dentro del contenedor ECS, aprovechar una capacidad Linux privilegiada para escapar hacia el host EC2 y consultar el Instance Metadata Service.

## Estado inicial

La sesión obtenida se ejecutaba como `www-data`. Inicialmente no era posible leer `/etc/shadow`, acceder a `/root` ni consultar IMDS, por lo que el acceso estaba limitado al contexto del contenedor.

## Proceso realizado

1. `capsh --print` mostró la capacidad `CAP_SYS_PTRACE`, que permite inspeccionar y modificar procesos.
2. `sudo -l` reveló que `www-data` podía ejecutar Vim como root sin contraseña.
3. Desde Vim se abrió una shell del sistema y `whoami` confirmó la escalada a root dentro del contenedor.
4. Se enumeraron los procesos y se seleccionó un proceso Python como objetivo.
5. Se estabilizó la terminal con `pty`, se revisó `inject.c` y se compiló con GCC.
6. El ejecutable utilizó `ptrace()` para inyectar un bind shell en el proceso objetivo.
7. La conexión a `172.17.0.1:5600` devolvió una shell root sobre el host, confirmando el escape del contenedor.
8. Desde el host se consultó `169.254.169.254`, se identificó el rol `ecs-instance-role` y se solicitaron sus credenciales temporales.
9. Las credenciales se exportaron y se validó la identidad asumida. Los valores completos se encuentran redactados en las evidencias públicas.

## Resultado

La combinación de una regla sudo insegura y `CAP_SYS_PTRACE` permitió pasar de un usuario web dentro del contenedor a root en el host EC2. Desde allí fue posible acceder a metadatos y credenciales del rol de instancia.

## Impacto

El aislamiento del contenedor fue comprometido. Un atacante podría interactuar con el sistema anfitrión y utilizar los permisos del rol de instancia contra otros servicios de AWS.

## Mitigación recomendada

- Eliminar reglas `NOPASSWD` sobre intérpretes, editores y binarios con escape a shell.
- Retirar `CAP_SYS_PTRACE` y ejecutar contenedores con el conjunto mínimo de capacidades.
- Utilizar usuario no root, sistema de archivos de solo lectura y controles de runtime.
- Exigir IMDSv2, limitar el hop limit y restringir el rol de instancia.
- Separar responsabilidades entre el rol de tarea y el rol de instancia.

## Evidencias

### Evidencia 01

Lectura del manual del reto ECS Breakout and Instance Metadata.

![Lectura del manual del reto ECS Breakout and Instance Metadata.](evidencias/01-p36-lectura-del-manual-del-reto-ecs-breakout-and-instance.png)

### Evidencia 02

Comprobaciones iniciales que mostraron las restricciones del usuario www-data.

![Comprobaciones iniciales que mostraron las restricciones del usuario www-data.](evidencias/02-p36-comprobaciones-iniciales-que-mostraron-las-restriccion.png)

### Evidencia 03

Revisión de capacidades Linux y detección de CAP_SYS_PTRACE.

![Revisión de capacidades Linux y detección de CAP_SYS_PTRACE.](evidencias/03-p37-revisi-n-de-capacidades-linux-y-detecci-n-de-cap-sys-p.png)

### Evidencia 04

Consulta de permisos sudo disponibles para el usuario www-data.

![Consulta de permisos sudo disponibles para el usuario www-data.](evidencias/04-p37-consulta-de-permisos-sudo-disponibles-para-el-usuario.png)

### Evidencia 05

Ejecución de Vim con privilegios elevados conforme a la regla insegura de sudoers.

![Ejecución de Vim con privilegios elevados conforme a la regla insegura de sudoers.](evidencias/05-p37-ejecuci-n-de-vim-con-privilegios-elevados-conforme-a-l.png)

### Evidencia 06

Obtención de una shell con privilegios de root mediante la ejecución de comandos desde Vim.

![Obtención de una shell con privilegios de root mediante la ejecución de comandos desde Vim.](evidencias/06-p38-obtenci-n-de-una-shell-con-privilegios-de-root-mediant.png)

### Evidencia 07

Confirmación de la escalada de www-data a root dentro del contenedor.

![Confirmación de la escalada de www-data a root dentro del contenedor.](evidencias/07-p38-confirmaci-n-de-la-escalada-de-www-data-a-root-dentro.png)

### Evidencia 08

Verificación de CAP_SYS_PTRACE después de obtener privilegios administrativos.

![Verificación de CAP_SYS_PTRACE después de obtener privilegios administrativos.](evidencias/08-p39-verificaci-n-de-cap-sys-ptrace-despu-s-de-obtener-priv.png)

### Evidencia 09

Enumeración de procesos activos mediante ps -ef.

![Enumeración de procesos activos mediante ps -ef.](evidencias/09-p39-enumeraci-n-de-procesos-activos-mediante-ps-ef.png)

### Evidencia 10

Identificación del proceso Python utilizado como objetivo de la inyección.

![Identificación del proceso Python utilizado como objetivo de la inyección.](evidencias/10-p39-identificaci-n-del-proceso-python-utilizado-como-objet.png)

### Evidencia 11

Creación de una terminal interactiva con Python y el módulo pty.

![Creación de una terminal interactiva con Python y el módulo pty.](evidencias/11-p40-creaci-n-de-una-terminal-interactiva-con-python-y-el-m.png)

### Evidencia 12

Revisión del código fuente inject.c antes de compilarlo.

![Revisión del código fuente inject.c antes de compilarlo.](evidencias/12-p40-revisi-n-del-c-digo-fuente-inject-c-antes-de-compilarl.png)

### Evidencia 13

Compilación del programa de inyección mediante gcc.

![Compilación del programa de inyección mediante gcc.](evidencias/13-p40-compilaci-n-del-programa-de-inyecci-n-mediante-gcc.png)

### Evidencia 14

Ejecución del programa inject sobre el proceso Python seleccionado.

![Ejecución del programa inject sobre el proceso Python seleccionado.](evidencias/14-p41-ejecuci-n-del-programa-inject-sobre-el-proceso-python.png)

### Evidencia 15

Conexión al bind shell y confirmación del acceso root al sistema anfitrión.

![Conexión al bind shell y confirmación del acceso root al sistema anfitrión.](evidencias/15-p41-conexi-n-al-bind-shell-y-confirmaci-n-del-acceso-root.png)

### Evidencia 16

Consulta del Instance Metadata Service desde el host comprometido.

![Consulta del Instance Metadata Service desde el host comprometido.](evidencias/16-p42-consulta-del-instance-metadata-service-desde-el-host-c.png)

### Evidencia 17

Identificación del rol IAM ecs-instance-role asociado a la instancia EC2.

![Identificación del rol IAM ecs-instance-role asociado a la instancia EC2.](evidencias/17-p42-identificaci-n-del-rol-iam-ecs-instance-role-asociado.png)

### Evidencia 18

Obtención de credenciales temporales del rol de instancia desde IMDS. *(contenido sensible ocultado para publicación)*

![Obtención de credenciales temporales del rol de instancia desde IMDS.](evidencias/18-p43-obtenci-n-de-credenciales-temporales-del-rol-de-instan.png)

### Evidencia 19

Exportación y validación de las credenciales del rol ecs-instance-role. *(contenido sensible ocultado para publicación)*

![Exportación y validación de las credenciales del rol ecs-instance-role.](evidencias/19-p43-exportaci-n-y-validaci-n-de-las-credenciales-del-rol-e.png)
