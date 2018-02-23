Documentación oficial: https://help.gnome.org/admin/system-admin-guide/stable/login-userlist-disable.html.en

### Crear perfil para GNOME
Primero necesitamos crear un perfil para el daemon de GNOME
Entramos a la carpeta `/etc/dconf/profile/` y creamos el archivo `gdm`:

```
root$  cd /etc/dconf/profile/
root$  vim gdm
```

En el archivo escribimos lo siguiente:

* /etc/dconf/profile/gdm

```
user-db:user
system-db:gdm
file-db:/usr/share/gdm/greeter-dconf-defaults
```

Luego, entramos a la carpeta `/etc/dconf/db/gdm.d/` y creamos el archivo `00-login-screen`:
```
root$  cd /etc/dconf/db/gdm.d/
root$  vim 00-login-screen
```
En donde escribimos:

* `/etc/dconf/db/gdm.d/00-login-screen`

```
[org/gnome/login-screen]
# Do not show the user list
disable-user-list=true
```

Finalmente, cargamos la configuración:

```
>  dconf update
```