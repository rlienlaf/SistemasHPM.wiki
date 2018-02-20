https://www.gnome-look.org/p/1013482/

https://github.com/vmavromatis/gnome-layout-manager     

# Instalación estilo Windows10 en GNOME

Para instalar el entorno de Windows en Linux, primero necesitamos que el computador tenga instalado las siguientes dependecias (se necesita root para esto):
```
>  dnf install unity-gtk-module-common zenity wget curl unzip
```

Después ejecutamos los siguientes comandos para instalarlo (esto se ejecuta como el usuario):
```
>  wget https://raw.githubusercontent.com/bill-mavromatis/gnome-layout-manager/master/layoutmanager.sh
>  chmod +x layoutmanager.sh
>  ./layoutmanager.sh --windows
```