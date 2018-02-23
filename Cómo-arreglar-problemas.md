# Errores en usuarios

## Errores al conectarse via SSH

A veces puede haber problemas con el servicio que permite las conexiones SSH, para lo mismo hay un par de cosas que podemos revisar:

* Primero podemos revisar si esta instalado:

```
root$  dnf install openssh openssh-server
```

* Segundo podemos revisar si el servicio esta corriendo:

```
root$  systemctl restart sshd
root$  systemctl enable sshd
```

* Tercero, podemos revisar si falta alguna regla en el firewall:

```
root$  firewall-cmd --add-service=ssh --permanent
root$  firewall-cmd --reload
root$  firewall-cmd --list-all
```

## Errores cargando escritorio gráfico

Puede ser un problema con el servicio que muestra los gráficos, el cual podemos reiniciar ejecutando el siguiente comando:

```
root$  systemctl restart gdm
```

## Errores montando cuentas

Hay cinco tipos de errores que pueden pasar si es que un equipo no monta cuentas:

### Error de red

Ya que el montado de cuentas y autenticación es por red, puede que haya algún problema con la conexión o configuración de la red.

También se puede probar a reiniciar el servicio de red, ejecutando el comando:

```
root$  systemctl restart NetworkManager
```

### Error de configuración

Puede que alguna configuración este mala, para arreglarlo hay que revisar la documentación de NFS Client y LDAP Cliente y revisar que las configuraciones hechas coincidan.

### Error de servicios

Es un error bastante común, puede que algún servicio haya fallado, para solucionarlo se pueden reiniciar todos los servicios correspondientes al montado de cuentas. Ejecutamos:

```
root$  systemctl restart autofs rpcbind sssd NetworkManager
```

### Error de SELinux

Es un error bastante común, para probarlo se puede ejecutar el comando:
```
root$  setenforce 0
```
Esto desactiva SELinux hasta que se reinicie el equipo, por mientras se puede ocupar normalmente. Si dicho comando arregló el problema es recomendable revisar la documentación de [Arreglando problemas de SELinux](https://github.com/rlienlaf/SistemasHPM/wiki/Arreglando-problemas-de-SELinux) para solucionar correctamente el problema.

### Error en Servidores

Un problema que puede ocurrir es que el problema provenga del servidor. Si el problema persiste en varios equipos, seguramente puede ser un problema del servidor.

# Errores en Servidores

## Servidor LDAP y NFS

### Error de red

Ya que el montado de cuentas y autenticación es por red, puede que haya algún problema con la conexión o configuración de la red.

También se puede probar a reiniciar el servicio de red, ejecutando el comando:

```
root$  systemctl restart NetworkManager
```

### Error de configuración

Puede que alguna configuración este mala, para arreglarlo hay que revisar la documentación de NFS Client y LDAP Cliente y revisar que las configuraciones hechas coincidan.

### Error de servicios

Es un error bastante común, puede que algún servicio haya fallado, para solucionarlo se pueden reiniciar todos los servicios correspondientes al montado de cuentas. Ejecutamos:

```
root$  systemctl restart rpcbind sssd slapd nfs NetworkManager nfs-server rpc-statd nfs-idmapd
```


### Error de SELinux

Es un error bastante común, para probarlo se puede ejecutar el comando:
```
root$  setenforce 0
```
Esto desactiva SELinux hasta que se reinicie el equipo, por mientras se puede ocupar normalmente. Si dicho comando arregló el problema es recomendable revisar la documentación de [Arreglando problemas de SELinux](https://github.com/rlienlaf/SistemasHPM/wiki/Arreglando-problemas-de-SELinux) para solucionar correctamente el problema.

### Errores de Firewall

Un posible error es que falte alguna regla en el Firewall. Podemos ejecutar los siguientes comandos para listar las reglas actuales y agregar todas las reglas necesarias, respectivamente.

```
root$  firewall-cmd --list-all
root$  firewall-cmd --add-service={ldap,ldaps,nfs,mountd,rpc-bind} --permanent
root$  firewall-cmd --reload
```