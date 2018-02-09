# Docker

## Instalación
Primero hay que configurar los repos :
```
>  dnf -y install dnf-plugins-core
>  dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
```
Luego, instalamos:
```
>  dnf install docker-ce
```

Finalmente iniciamos y habilitamos Docker:
```
>  systemctl start docker
>  systemctl enable docker
```

## Prueba
Para probar si Docker se instaló correctamente, podemos ejecutar el comando:
```
>  docker run hello-world
```