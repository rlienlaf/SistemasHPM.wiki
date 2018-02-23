## Descargar Archivos

Para crear los usuarios necesitamos los archivos de la carpeta ldap/ del proyecto y necesitamos descomprimir skel.tar.gz dentro de la misma.

```
root$  git vlone https://github.com/rlienlaf/SistemasHPM.git
root$  cd SistemasHPM/
root$  cd ldap/
root$  tar -xvf skel.tar.gz
```

## Configurar escritorio usuarios

Primeramente, es necesario que se configuren los directorios para los usuarios nuevos, para ello utilizaremos el script `configurar_escritorio_usuarios.sh`

```
root$  sh configurar_escritorio_usuarios.sh
```

## Crear nuevos usuarios 

Dentro de la carpeta `SistemasHPM/ldap/` ejecutamos el script `crear_usuario.sh`:

```
root$  crear_usuario.sh
```
Al ejecutar el script nos pedirá un nombre de usuario y una contraseña para el nuevo usuario.

## Cambiar contraseña usuario

Dentro de la carpeta `SistemasHPM/ldap/` ejecutamos el script `cambiar_password.sh`:

```
root$  sh cambiar_password.sh
```

Al ejecutar el script nos pedirá un nombre de usuario existente y una nueva contraseña para el usuario.