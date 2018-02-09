# Configuración inicial

## NTP
* Instalar NTP y configurar firewall:
```
>  dnf install ntp
>  systemctl start ntpd
>  systemctl enable ntpd
>  firewall-cmd --permanent --add-service=ntp
>  firewall-cmd --reload
```

* Agregar al archivo `/etc/ntp.conf` las siguientes lineas:
```
server 3.cl.pool.ntp.org iburst
server 1.south-america.pool.ntp.org iburst
server 2.south-america.pool.ntp.org iburst
```

Debería quedar algo como esto:
```
driftfile /var/lib/ntp/ntp.drift

restrict default nomodify notrap nopeer noquery kod limited

restrict 127.0.0.1
restrict ::1

server 3.cl.pool.ntp.org iburst
server 1.south-america.pool.ntp.org iburst
server 2.south-america.pool.ntp.org iburst
```

* Reiniciar ntpd
```
>  systemctl restart ntpd
```

## Modificar los repositorios
En el directorio `/etc/yum.repos.d/`, modificar el archivo `fedora.repo`, en donde descomentamos la linea de `baseurl` y la cambiamos para que quede (ajustar dependiendo la versión de Fedora instalada):
```
baseurl=http://ftp.inf.utfsm.cl/fedora/linux/releases/27/Everything/x86_64/os/ 
```
Además, comentar la línea `mirrorlist` en caso de existir.

Para finalizar, tirar el comando:
```
>  yum clean all
```

## Actualizar

Finalmente actualizamos todos los paquetes del sistema:
```
>  dnf update
```