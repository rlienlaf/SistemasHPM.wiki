# Docker

## Instalación
Primero hay que configurar los repos :
```
dnf -y install dnf-plugins-core
dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
```
Luego, instalamos:
```
dnf install docker-ce
```
