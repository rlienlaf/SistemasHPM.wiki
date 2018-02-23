# Docker

## Instalación
Primero hay que configurar los repos :
```
root$  dnf -y install dnf-plugins-core
root$  dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
```
Luego, instalamos:
```
root$  dnf install docker-ce
```

Finalmente iniciamos y habilitamos Docker:
```
root$  systemctl start docker
root$  systemctl enable docker
```

## Prueba
Para probar si Docker se instaló correctamente, podemos ejecutar el comando:
```
root$  docker run hello-world
```

# Docker-compose
## Instalación
Ejecutamos los siguientes comandos:

```
root$  curl -L https://github.com/docker/compose/releases/download/1.19.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
root$  chmod +x /usr/local/bin/docker-compose
```

## Prueba
Para testear que docker-compose se instaló correctamente, podemos ejecutar:
```
root$  docker-compose --version
```