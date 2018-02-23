# Configuración inicial

## NTP
1. Instalar NTP y configurar firewall:
```
root$  dnf install ntp
root$  systemctl start ntpd
root$  systemctl enable ntpd sshd
root$  firewall-cmd --permanent --add-service={ntp,ssh}
root$  firewall-cmd --reload
```

2. Agregar al archivo `/etc/ntp.conf` las siguientes lineas:

* `/etc/ntp.conf`

```
server 3.cl.pool.ntp.org iburst
server 1.south-america.pool.ntp.org iburst
server 2.south-america.pool.ntp.org iburst
```

Debería quedar algo como esto:

* `/etc/ntp.conf`

```
driftfile /var/lib/ntp/ntp.drift

restrict default nomodify notrap nopeer noquery kod limited

restrict 127.0.0.1
restrict ::1

server 3.cl.pool.ntp.org iburst
server 1.south-america.pool.ntp.org iburst
server 2.south-america.pool.ntp.org iburst
```

3.  Reiniciar ntpd
```
root$  systemctl restart ntpd
```

## Modificar los repositorios
En el directorio `/etc/yum.repos.d/`, modificar el archivo `fedora.repo`, en donde descomentamos la linea de `baseurl` y la cambiamos para que quede (ajustar dependiendo la versión de Fedora instalada):

`/etc/yum.repos.d/fedora.repo`

```
baseurl=http://ftp.inf.utfsm.cl/fedora/linux/releases/27/Everything/x86_64/os/ 
```
Además, comentar la línea `mirrorlist` en caso de existir.

Para finalizar, tirar el comando:
```
root$  yum clean all
```

## Actualizar

Finalmente actualizamos todos los paquetes del sistema:
```
root$  dnf -y install vim cockpit
root$  systemctl enable --now cockpit.socket
root$  firewall-cmd --add-service=cockpit --permanent
root$  firewall-cmd --reload
root$  dnf update
```