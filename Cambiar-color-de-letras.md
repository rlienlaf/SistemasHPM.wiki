# Cambiar color de letras en iconos escritorio

Para cambiar el color de las letras para un usuario, es necesario crear un archivo `gtk.css` en la carpeta `~/.config/gtk-3.0/`

```
usuario$  cd ~/.config/gtk-3.0/
usuario$  vim gtk.css
```

En donde escribimos lo siguiente:

* /home/{usuario}/.config/gtk-3.0/gtk.css

```
.nautilus-desktop.nautilus-canvas-item {
color: white;
}
```
Podemos reemplazar `white` por el color que queramos.

Es necesario reiniciar para aplicar los cambios.