https://www.server-world.info/en/note?os=Fedora_27&p=openldap&f=3

# LDAP SERVER

# LDAP CLIENT
Instalar dependecias:
```
>  dnf -y install openldap-clients sssd sssd-ldap
```
Luego nos sincronizamos con el servidor:
```
>  authconfig --enableldap --enableldaptls --enableldapauth --ldapserver=10.7.164.145 --ldapbasedn="dc=hpm,dc=cl" --enablemkhomedir --update
```
**Importante:** 10.7.164.145 es la IP del servidor en donde se configuró LDAP, cambiar dicha IP en el comando a la IP del servidor de LDAP que se esté utilizando.

Luego, habilitamos las conexiones externas, para ello editamos el archivo `/etc/sssd/sssd.conf`, en donde buscamos la sección `[domain/default]` y le agregamos la línea:
```
ldap_tls_reqcert = allow 
```
Debería quedar algo parecido a:

* /etc/sssd/sssd.conf
```
[domain/default]

id_provider = ldap
autofs_provider = ldap
auth_provider = ldap
chpass_provider = ldap
ldap_uri = ldap://10.7.164.145/
ldap_search_base = dc=hpm,dc=cl
ldap_id_use_start_tls = True
ldap_tls_cacertdir = /etc/openldap/certs
cache_credentials = True
ldap_tls_reqcert = allow
[sssd]
  ...

```
**Importante:** 10.7.164.145 es la IP del servidor en donde se configuró LDAP, cambiar dicha IP en el archivo a la IP del servidor de LDAP que se esté utilizando.

Guardamos el archivo y reiniciamos el servicio sssd para cargar los cambios:
```
>  systemctl restart sssd
```
Además modificamos el archivo (en caso de existir) `/etc/nsswitch.conf`, en donde cambiamos la línea `automount` a:
```
automount:  ldap files
```

# NFS SERVER

Instalamos los paquetes:

```
dnf -y install nfs-utils 
```
Luego, modificamos el archivo `/etc/exports`, en donde escribimos:

```
/home 10.7.0.0/16(rw,sync,no_root_squash)
```

Después, iniciamos y habilitamos los servicios:
```
systemctl start rpcbind autofs
systemctl enable rpcbind autofs
```

Finalmente, agregamos el servicio al firewall:

```
>  firewall-cmd --add-service=nfs --permanent
>  firewall-cmd --reload
```

# NFS CLIENT

Instalar dependecias:
```
>  dnf -y install nfs-utils autofs
```

Reiniciamos y habilitamos el servicio:
```
>  systemctl restart rpcbind
>  systemctl enable rpcbind
```
Luego, modificamos el archivo `/etc/auto.master`, en donde agregamos al final la siguiente línea (y dejamos una línea vacía al final):
* /etc/auto.master
```
/home /etc/auto.home --timeout=300

```
Es **importante** que el archivo `/etc/auto.master` tenga al final una línea vacía.

Luego, creamos el archivo `/etc/auto.home`, en donde escribimos la línea:
* /etc/auto.home
```
* -fstype=nfs,rw,nosuid,soft  10.7.164.145:/home/&
```
**Importante:** 10.7.164.145 es la IP del servidor en donde se configuró NFS, cambiar dicha IP en la línea a la IP del servidor de NFS que se esté utilizando.

Finalmente, recargamos el servicio de montado autofs:
```
>  systemctl restart autofs
```