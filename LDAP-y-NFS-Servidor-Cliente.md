https://www.server-world.info/en/note?os=Fedora_27&p=openldap


LDAP es el servicio para autenticar usuarios, mientras que NFS es el servicio para transferir archivos. Por lo mismo, un equipo cualquiera (cliente) debe tener ambos servicios instalados, mientras que para el Servidor se pueden usar uno para LDAP server y otro para NFS server, sin embargo, es recomendable que ambos servidores sean el mismo.

**Importante:** Recordar que cualquier servidor que no sea el dedicado a LDAP y NFS se considera como cliente. Por ejemplo: para el servidor de la nube, se debe seguir la documentacion de LDAP client y NFS cliente, y no la de servidor.


# LDAP SERVER

## Instalando
Instalamos las dependencias:
```
root$  dnf -y install openldap-servers openldap-clients
```

Luego, ejecutamos los siguientes comandos para iniciar una configuración default:

```
root$  cp /usr/share/openldap-servers/DB_CONFIG.example /var/lib/ldap/DB_CONFIG 
root$  chown ldap. /var/lib/ldap/DB_CONFIG 
```

Iniciamos y habilitamos el servicio:

```
root$  systemctl start slapd
root$  systemctl enable slapd
```

### Creamos una politica para SELinux:
Instalamos:
```
root$  dnf -y install checkpolicy policycoreutils-python-utils 
```

Creamos un archivo `slapd.te` y escribimos:

* slapd.te

```
module slapd 1.0;

require {
        type slapd_t;
        type slapd_db_t;
        class file map;
}

#============= slapd_t ==============
allow slapd_t slapd_db_t:file map;
```

Activamos la configuración:

```
root$  checkmodule -m -M -o slapd.mod slapd.te 
root$  semodule_package --outfile slapd.pp --module slapd.mod 
root$  semodule -i slapd.pp 
```

## Configurando la configuración del admin de LDAP

Ejecutamos el comando:
```
root$  slappasswd 
```
Aquí podemos ingresar una contraseña y nos la devolverá encriptada, de la forma `{SSHA}xxxxxxxxxxxxxxxxxxxx`, copiamos esta contraseña encriptada.

Creamos el archivo `chrootpw.ldif` (reemplazar la clave donde sea necesario):

* chrootpw.ldif

```
dn: olcDatabase={0}config,cn=config
changetype: modify
add: olcRootPW
# Aqui va la contraseña encriptada que obtuvimos anteriormente:
olcRootPW: {SSHA}xxxxxxxxxxxxxxxxxxxxxxxx
```

Cargamos la configuración recien hecha:
```
root$  ldapadd -Y EXTERNAL -H ldapi:/// -f chrootpw.ldif 
```

Luego, importamos algunos esquemas para nuestro servicio de LDAP:

```
root$  ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/openldap/schema/cosine.ldif 
root$  ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/openldap/schema/nis.ldif 
root$  ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/openldap/schema/inetorgperson.ldif
```

## Configurando la base de datos de LDAP

Generamos una clave para la base de datos (podemos usar la misma que para el admin):
```
root$  slappasswd
```
Recibimos una clave encriptada nuevamente, de la forma: `{SSHA}xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

Creamos un archivo `chdomain.ldif `, y escribimos (reemplazar la clave donde sea necesario):

* chdomain.ldif

```
dn: olcDatabase={1}monitor,cn=config
changetype: modify
replace: olcAccess
olcAccess: {0}to * by dn.base="gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth"
  read by dn.base="cn=Manager,dc=hpm,dc=cl" read by * none

dn: olcDatabase={2}mdb,cn=config
changetype: modify
replace: olcSuffix
olcSuffix: dc=hpm,dc=cl

dn: olcDatabase={2}mdb,cn=config
changetype: modify
replace: olcRootDN
olcRootDN: cn=Manager,dc=hpm,dc=cl

dn: olcDatabase={2}mdb,cn=config
changetype: modify
add: olcRootPW
# Aqui agregamos la clave encriptada:
olcRootPW: {SSHA}xxxxxxxxxxxxxxxxxxxxxxxx

dn: olcDatabase={2}mdb,cn=config
changetype: modify
add: olcAccess
olcAccess: {0}to attrs=userPassword,shadowLastChange by
  dn="cn=Manager,dc=hpm,dc=cl" write by anonymous auth by self write by * none
olcAccess: {1}to dn.base="" by * read
olcAccess: {2}to * by dn="cn=Manager,dc=hpm,dc=cl" write by * read
``` 

Cargamos la configuración:

```
root$  ldapmodify -Y EXTERNAL -H ldapi:/// -f chdomain.ldif 
```

## Configurando el dominio:

Creamos el archivo `basedomain.ldif` y escribimos:

* `basedomain.ldif`

```
dn: dc=hpm,dc=cl
objectClass: top
objectClass: dcObject
objectclass: organization
o: Hospital Puerto Montt
dc: hpm

dn: cn=Manager,dc=hpm,dc=cl
objectClass: organizationalRole
cn: Manager
description: Directory Manager

dn: ou=People,dc=hpm,dc=cl
objectClass: organizationalUnit
ou: People

dn: ou=Group,dc=hpm,dc=cl
objectClass: organizationalUnit
ou: Group
```

Cargamos nuestra configuración:

```
root$  ldapadd -x -D cn=Manager,dc=srv,dc=world -W -f basedomain.ldif 
```

## Creando certificados SSL para LDAP

Entramos a la carpeta `/etc/pki/tls/certs`
```
root$  cd /etc/pki/tls/certs 
```

Ejecutamos el siguiente comando para generar una llave, el cual nos pedirá ingresar una contraseña:

```
root$  make server.key 
```

Para que no nos pidan esta contraseña cada vez que ingresemos, ejecutamos el siguiente comando:
```
root$  openssl rsa -in server.key -out server.key 
```

Luego, generamos un certificado con la llave que creamos:
```
root$  make server.csr 
```
Este comando nos pedirá ingresar unos datos, los cuales en orden son:
```
Country Name (2 letter code) [XX]:      # El código del país, en nuestro caso: CL
State or Province Name (full name) []:      # La región, en nuestro caso: Los Lagos
Locality Name (eg, city) [Default City]:       # La ciudad, en nuestro caso: Puerto Montt
Organization Name (eg, company) [Default Company Ltd]:        # La empresa, en nuestro caso: Hospital Puerto Montt
Organizational Unit Name (eg, section) []:      # El departamento, en nuestro caso: TI
Common Name (eg, your name or your server's hostname) []:        # El nombre del servidor, en este caso: ldap.hpm.cl
Email Address []:         # El email del administrador, puede ser: cmoncada@ssdr.gob.cl

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:     # Una contraseña
An optional company name []:     # Un nombre opcional, puede ser: HPM
```

Finalmente, firmamos nuestro certificado ejecutando el comando:
```
root$  openssl x509 -in server.csr -out server.crt -req -signkey server.key -days 3650 
```

## Configurando el servidor LDAP con los certificados

Copiamos los certificados que recién hicimos:

```
root$  cp /etc/pki/tls/certs/server.key /etc/pki/tls/certs/server.crt /etc/pki/tls/certs/ca-bundle.crt /etc/openldap/certs/ 
```

Les asignamos los permisos correspondientes:

```
root$  chown ldap. /etc/openldap/certs/server.key /etc/openldap/certs/server.crt /etc/openldap/certs/ca-bundle.crt 
```

Creamos el archivo `mod_ssl.ldif`, en donde escribimos:

* mod_ssl.ldif 

```
dn: cn=config
changetype: modify
add: olcTLSCACertificateFile
olcTLSCACertificateFile: /etc/openldap/certs/ca-bundle.crt
-
replace: olcTLSCertificateFile
olcTLSCertificateFile: /etc/openldap/certs/server.crt
-
replace: olcTLSCertificateKeyFile
olcTLSCertificateKeyFile: /etc/openldap/certs/server.key
```

Cargamos nuestra configuración:

```
root$  ldapmodify -Y EXTERNAL -H ldapi:/// -f mod_ssl.ldif 
```

Finalmente, reiniciamos el servicio para cargar todo y agregamos los servicios al firewall:

```
root$  systemctl restart slapd 
root$  firewall-cmd --add-service={ldap,ldaps} --permanent 
root$  firewall-cmd --reload 
```

# LDAP CLIENT
Instalar dependencias:
```
root$  dnf -y install openldap-clients sssd sssd-ldap
```
Luego nos sincronizamos con el servidor:
```
root$  authconfig --enableldap --enableldaptls --enableldapauth --ldapserver=10.7.164.145 --ldapbasedn="dc=hpm,dc=cl" --enablemkhomedir --update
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
root$  systemctl restart sssd
```
Además modificamos el archivo (en caso de existir) `/etc/nsswitch.conf`, en donde cambiamos la línea `automount` a:
```
automount:  ldap files
```

# NFS SERVER

Instalamos los paquetes:

```
root$  dnf -y install nfs-utils rpcbind
```
Luego, modificamos el archivo `/etc/exports`, en donde escribimos:

* `/etc/exports`

```
/home 10.7.0.0/16(rw,sync,no_root_squash)
```

Después, iniciamos y habilitamos los servicios:
```
root$  systemctl start rpcbind nfs
root$  systemctl enable rpcbind nfs
```

Finalmente, agregamos el servicio al firewall:

```
root$  firewall-cmd --add-service={nfs,rpc-bind,mountd} --permanent
root$  firewall-cmd --reload
```

# NFS CLIENT

Instalar dependecias:
```
root$  dnf -y install nfs-utils autofs rpcbind
```

Reiniciamos y habilitamos el servicio:
```
root$  systemctl restart rpcbind autofs
root$  systemctl enable rpcbind autofs
```
Luego, modificamos el archivo `/etc/auto.master`, en donde agregamos al final la siguiente línea (y dejamos una línea vacía al final):
* /etc/auto.master
```
/home /etc/auto.home --timeout=300
# <- DEJAR EN BLANCO ESTA LINEA ->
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
root$  systemctl restart autofs
```