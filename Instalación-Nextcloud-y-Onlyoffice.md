## Git
Primeramente necesitamos instalar Git:
```
root$  dnf install git
```

## Descargamos el repositorio 

Bajamos el repositorio con Git:

```
root$  git clone --recursive https://github.com/ONLYOFFICE/docker-onlyoffice-owncloud
root$  cd docker-onlyoffice-owncloud
root$  git submodule update --remote
```
## Configuración
El repositorio originalmente instala Owncloud, pero podemos cambiar esto modificando el archivo `docker-compose.yml`, cambiamos la línea:
```
    image: owncloud:fpm  
```
por la línea:
```
    image: nextcloud:fpm  
```

Además, por defecto los puertos para acceder a Nextcloud serán 80 (http) y 443 (https). De ser necesario podemos cambiar esto al modificar las líneas:
```
  ports:
    - 80:80
    - 443:443    
```
por: (para este caso al server se accederá por el puerto 10080 y 10443)
```
  ports:
    - 10080:80
    - 10443:443 
```

## Iniciar Containers
Iniciamos los containers de Docker. Cada vez que queramos levantar los containers ejecutamos:
```
root$  docker-compose up --build -d
```

## Creando el administrador
Una vez creados todos los containers, accedemos a través del navegador al servidor:  
`<ip-del-servidor>:10080` (el puerto depende si se cambió en el paso anterior o no)
Luego, seguimos los pasos en la página para crear un administrador.

## Configurando los servidores
Una vez creado el administrador, volvemos a la terminal, y dentro de la carpeta donde nos encontrábamos ejecutamos el siguiente comando:
```
root$  ./set_configuration.sh
```