# Escalada y escape del contenedor — LAB-024 DogCat

## Root dentro del contenedor

La búsqueda de archivos SUID devolvió, entre otros, /usr/bin/env. La evidencia de ejecución fue:

~~~text
uid=33(www-data) gid=33(www-data) euid=0(root) egid=0(root) groups=0(root),33(www-data)
~~~

El euid 0 confirmó root dentro del contenedor. No se obtuvo una sesión SSH como root.

## Montaje compartido

La lectura de /proc/mounts mostró /opt/backups montado desde el dispositivo del host con permisos de escritura. El directorio contenía backup.sh y backup.tar. backup.sh ejecutaba una copia del árbol /root/container hacia un archivo tar bajo el directorio de respaldo del host.

El acceso de escritura al volumen y la ejecución periódica del script ampliaban el impacto de comprometer el contenedor. La actualización del tamaño y contenido de backup.tar en las observaciones respaldó que la tarea se ejecutaba periódicamente.

## Obtener la cuarta bandera

Con el proceso privilegiado disponible, se añadió al script una línea que copia el archivo de bandera del host hacia /root/container/backup/flag4.txt. Esa ruta queda visible dentro del contenedor como /opt/backups/flag4.txt. Después de la siguiente ejecución del respaldo, la lectura del archivo compartido devolvió la cuarta bandera.

La ruta completa y el valor de la bandera se omiten de esta evidencia pública. El comando utilizado se documenta en 06-Comandos/COMANDOS.md sin copiar el valor de ninguna bandera.

## Impacto

El compromiso inicial del servicio web permitió ejecutar comandos como www-data; un SUID mal configurado elevó el proceso a root dentro del contenedor. Un montaje de escritura desde el host y un respaldo privilegiado conectaron ese compromiso con el sistema anfitrión y expusieron un archivo reservado al usuario root del host.

## Correcciones

1. Quitar el bit SUID innecesario de env y revisar el inventario SUID de la imagen.
2. No montar rutas sensibles del host con escritura disponible a servicios web.
3. Aislar el contenedor con usuario no privilegiado, perfiles seccomp/AppArmor y capacidades mínimas.
4. Ejecutar el respaldo desde el host con una configuración no modificable por el contenedor.
5. No copiar archivos del host hacia volúmenes expuestos a contenedores comprometibles.
