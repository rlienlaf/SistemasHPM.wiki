Documentación oficial: http://diocesanos.es/blogs/equipotic/2014/10/02/creando-enlaces-en-el-escritorio-gnome-de-linux/


## Activar iconos en escritorio

Por defecto los iconos en el escritorio están desactivados, por lo que hay que ejecutar un comando para activarlos:

```
usuario$  gsettings set org.gnome.desktop.background show-desktop-icons true
```

## Creando un Acceso directo

Para crear un icono, en la carpeta Escritorio (o Desktop) del usuario, creamos un archivo `nombre.desktop`. Por ejemplo, para crear un acceso a la Intranet podemos crear un archivo `intranet.desktop`, en donde escribimos lo siguiente:

* `intranet.desktop`

```
[Desktop Entry]
#Nombre que tendrá el Acceso directo
Name=Intranet  
# Ruta al icono que tendra el acceso directo
Icon=/usr/share/icons/hicolor/256x256/apps/firefox.png
Type=Application
# Comando que ejecutará el acceso directo
Exec=firefox "10.7.120.68/hpm_intro"
# Indica que no se necesita abrir una terminal para ejecutarlo
Terminal=false
```

## Activar Acceso directo

Para finalmente activar el icono, es necesario abrir el `nombre.desktop` que aparecerá en el escritorio y darle permisos de confianza.