## Instalación

Primeramente instalamos Ansible en el servidor que sera el Master:
```
root$  dnf install ansible
```

## Configurar llave SSH

Para mandar ordenes a los equipos esclavos, es necesario crear un par de llave SSH para que Ansible se autentifique.

Para crear un par de llaves SSH ejecutamos el comando:

```
root$  ssh-keygen -t rsa
```

Al ejecutar el comando pedirá que ingresemos unos datos, por facilidad de uso es mejor dejar estos tres campos vacíos, así que con pulsar "enter" tres veces bastará para completar el comando.

Al finalizar el comando aparecerá una imágen con extraños caracteres, esto significa que terminó correctamente.

## Deshabilitar chequeo de ssh-host-key
Documentación oficial: https://linuxcommando.blogspot.cl/2008/10/how-to-disable-ssh-host-key-checking.html

Modificamos el archivo `/etc/ssh/ssh_config`, y agregamos las siguientes líneas al inicio del archivo:

```
Host 10.7.*.*
   StrictHostKeyChecking no
   UserKnownHostsFile=/dev/null
```

## Configurar un equipo automáticamente

Para agregar un equipo a la lista de esclavos de Ansible, solo basta con utilizar el script implementado `agregar_equipo.sh` del repositorio, ejecutando el comando:

```
root$  sh agregar_equipo.sh
```

Este script nos pedirá la **IP del equipo a agregar**. Enviará nuestra configuración hacia el equipo dado y agregará el equipo a la configuración de Ansible.

## Configurando manualmente

En caso de ocurrir algún problema, se puede utilizar el script nuevamente para agregar el equipo a las configuraciones necesarias.

El archivo en donde están listados los equipos esclavos es `/etc/ansible/hosts`

La estructura del archivo `/etc/ansible/hosts` es de la siguiente forma:

* `/etc/ansible/hosts`

```
 ...
[nombre_grupo]
ip_server_1
ip_server_2
ip_server_3
 ...
```

Entre corchetes "[ ]" va el nombre del grupo al que pertenecerán los equipos listados a continuación, ejemplo:

* `/etc/ansible/hosts`

```
 ...

[carlitos]
10.7.164.22
10.7.164.145

[H1_farmacia]
10.7.164.188
10.7.164.190
10.7.164.189

 ...
```

Para este ejemplo los equipos `10.7.164.22` y `10.7.164.145` pertenecen al grupo `carlitos`, mientras que `10.7.164.188`, `10.7.164.189` y `10.7.164.190` pertenecen al grupo `H1_farmacia`

## Uso de Ansible

Ansible tiene tres formas de utilizarse para ejecutar comandos a uno o múltiples equipos.

* La primera forma es utilizar el comando Ansible para mandar un comando a un equipo, un grupo o a todos los equipos:

```
$  ansible {objetivo} -a "{comando}"
```

Ejemplo:

```
root$  ansible 10.7.164.190 -a "mkdir test"
root$  ansible H1_farmacia -a "mkdir test"
root$  ansible all -a "mkdir test"
```

El primero comando creará un directorio `test/` en la IP 10.7.164.190, el segundo lo hará en todos los equipos listados en el grupo H1_farmacia, y el tercero lo hará en todos los equipos agregados en Ansible.

* La segunda forma es utilizar el comando Ansible para realizar comandos sobre un equipo, un grupo o a todos los equipos:

```
$  ansible {objetivo} -m {comando}
```

Ejemplo:

```
root$  ansible 10.7.164.190 -m ping
root$  ansible H1_farmacia -m ping
root$  ansible all -m ping
```

El primero comando realizará un ping al equipo con IP 10.7.164.190, el segundo a todos los equipos listados en el grupor H1_farmacia y el tercero hará ping a todos los equipos agregados en Ansible.

Esta forma de utilizar el comando Ansible está basada en módulos (de ahí el -m en el comando), existe una gran variedad de módulos implementados en Ansible, es cosa de buscar en Google si alguno en particular está implementado.

De hecho, existe un módulo que nos permite simular la primera forma en de usar Ansible mencionada más arriba:

```
$  ansible {objetivo} -m shell -a "{comando}"
```

Ejemplo:

```
root$  ansible all -m shell -a "yum update"
```

Este comando tirará `yum update` (actualizar todos los paquetes instalados) en todos los equipos agregados a Ansible.

* La tercera forma es utilizar los llamados "Playbooks" en Ansible

 Los Playbooks son un conjunto de órdenes con cierta estructura que permiten relizar diversas y complejas tareas hacia los equipos. El rango de tareas va desde actualizar los equipos hasta instalar y configurar distintas bases de datos por equipo.

Una amplia documentación sobre cómo escribir Playbooks se puede encontrar en [Documentación Playbooks](http://docs.ansible.com/ansible/latest/playbooks.html).

Un ejemplo de un Playbook es el siguiente:

* actualizar_equipos.yml

```
- hosts: carlitos
  tasks:
  - name: Actualiza todos los paquetes ("*") a su versión más nueva (latest)
    yum: 
      name="*"
      state=latest
```

Este Playbook lo que hace es ejecutar `yum update` en todos los equipos del grupo "carlitos" (indicado en la línea de hosts).

Para correr un Playbook, solo es necesario ejecutar el comando:

```
root$  ansible-playbook {nombre_del_playbook.yml}
```

Para el caso del Playbook de ejemplo de arriba, el comando a ejecutar sería:

```
root$  ansible-playbook actualizar_equipos.yml
```