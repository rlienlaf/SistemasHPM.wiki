Documentación oficial: https://github.com/vmavromatis/gnome-layout-manager     

# Instalación estilo Windows10 en GNOME

Para instalar el entorno de Windows en Linux, primero necesitamos que el computador tenga instalado las siguientes dependecias (se necesita root para esto):
```
root$  dnf install unity-gtk-module-common zenity wget curl unzip
```

Después ejecutamos los siguientes comandos para instalarlo (esto se ejecuta como el usuario):
```
usuario$  wget https://raw.githubusercontent.com/bill-mavromatis/gnome-layout-manager/master/layoutmanager.sh
usuario$  chmod +x layoutmanager.sh
usuario$  ./layoutmanager.sh --windows
```

# Desinstalar Escritorio Windows 10

Para el usuario que se le quiera desinstalar, ejecutar el comando:

```
usuario$  sh ~/layoutmanager.sh --vanilla
```