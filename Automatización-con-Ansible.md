## Instalación

Primeramente instalamos Ansible en el servidor que sera el Master:
```
dnf install ansible
```

## Configurar llave SSH

Para mandar ordenes a los equipos esclavos, es necesario crear un par de llave SSH para que Ansible se autentifique.

Para crear un par de llaves SSH ejecutamos el comando:

```
ssh-keygen -t rsa
```

Al ejecutar el comando pedirá que ingresemos unos datos, por facilidad de uso es mejor dejar estos tres campos vacíos, así que con pulsar "enter" tres veces bastará para completar el comando.

Al finalizar el comando aparecerá una imágen con extraños caracteres, esto significa que terminó correctamente.

## Configurar un equipo

Para agregar un equipo a la lista de esclavos de Ansible, solo basta con utilizar el script implementado `agregar_equipo.sh` ejecutando el comando:

```
sh agregar_equipo.sh
```

Este script nos pedirá la **IP del equipo a agregar**. Enviará nuestra configuración hacia el equipo dado y agregará el equipo a la configuración de Ansible.

## Configurando manualmente

En caso de ocurrir algún problema, se puede utilizar el script nuevamente para agregar el equipo a las configuraciones necesarias.

El archivo en donde están listados los equipos esclavos es `/etc/ansible/hosts`

La estructura del archivo `/etc/ansible/hosts` es de la siguiente forma:

```
 ...
[nombre_grupo]
ip_server_1
ip_server_2
ip_server_3
 ...
```

Entre corchetes "[ ]" va el nombre del grupo al que pertenecerán los equipos listados a continuación, ejemplo:

```
[carlitos]
10.7.164.22
10.7.164.145

[H1_farmacia]
10.7.164.188
10.7.164.190
10.7.164.189
```

Para este ejemplo los equipos `10.7.164.22` y `10.7.164.145` pertenecen al grupo `carlitos`, mientras que `10.7.164.188`, `10.7.164.189` y `10.7.164.190` pertenecen al grupo `H1_farmacia`

## Uso de Ansible