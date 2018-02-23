Es bastante común que ocurran problemas con el servicio de seguridad SELinux, pero dichos problemas suelen ser bastante fáciles de resolver, aunque pueden requerir un par de pasos.

# Instalar herramientas
Es recomendable instalar herramientas que ayuden a debugear SELinux:
```
root$  dnf install setroubleshoot setools
```

# Revisar logs

Con las herramientas instaladas revisar los logs se vuelve muy fácil, y hasta las herramientras entregan los comando a ejecutar para solucionar los problemas. Para revisar los logs ejecutamos:

```
root$  sealert -a /var/log/audit/audit.log
```

Este comando entregará un X número de alertas, lo cual se verá escrito en la primera línea:
```
100% done found X alerts in /var/log/audit/audit.log
```
Para cada alerta, las herramientas instaladas ofrecen de 1 a 3 soluciones distintas, con un respectivo porcentaje % de confiabilidad de la solución. Cada solución esta separada por una línea de asteriscos (*****************) en donde sale escrito el porcentaje de confianza, ejemplo:

```
*****  Plugin catchall_labels (83.8 confidence) suggests  ********************
```

Finalmente, la solución que se da esta compuesta por una breve explicación seguida de uno o dos comandos a ejecutar, los cuales estarán escritos explicitamente. Ejemplo:

```
*****  Plugin catchall (17.1 confidence) suggests  ***************************

If you believe that httpd should be allowed getattr access on the index.html file by default.
Then you should report this as a bug.
You can generate a local policy module to allow this access.
Do
allow this access for now by executing:
# grep httpd /var/log/audit/audit.log | audit2allow -M mypol
# semodule -i mypol.pp
```

En donde los comandos a ejecutar en el ejemplo serían `grep httpd /var/log/audit/audit.log | audit2allow -M mypol` seguido por `semodule -i mypol.pp`.

De todas las soluciones que se dan, las primeras son las mejores, mientras que la última (y quizás la única que aparezca) siempre funcionará.

Finalmente, repetir el proceso por cada alerta que aparezca.

## Plan B

En caso de que nada lo solucione, siempre se puede desactivar momentáneamente SELinux, ejecutando el comando:

```
root$  setenforce 0
```

SELinux volverá a iniciarse al reiniciarse el equipo.
