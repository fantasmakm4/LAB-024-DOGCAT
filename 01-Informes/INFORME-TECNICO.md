# Informe técnico — LAB-024 DogCat

## Alcance y estado

Máquina: TryHackMe DogCat. IP final de la instancia: 10.65.128.55. La IP 10.66.146.79 corresponde a una instancia anterior que se reinició durante la práctica. El escaneo y la enumeración de directorios se hicieron sobre la primera instancia; la explotación y la recuperación final de las cuatro banderas se completaron tras el reinicio.

El trabajo se limitó a la máquina asignada por TryHackMe. Se recuperaron cuatro banderas, incluida la última desde un volumen compartido con el host. No se conserva una captura del panel de TryHackMe que muestre la validación individual de las respuestas.

## Resumen ejecutivo

El sitio usa PHP 7.4.3 y Apache 2.4.38. La página recibe un valor view y lo concatena a include. La aplicación solo comprueba que la entrada contenga dog o cat; el parámetro ext permite sustituir la extensión .php predeterminada. Se aprovechó esa combinación para leer archivos locales mediante traversal.

La fuente de index.php confirmó el flujo vulnerable. La lectura del registro de acceso con una etiqueta PHP en el User-Agent convirtió el LFI en ejecución de comandos. El proceso web operaba como www-data. El binario SUID /usr/bin/env permitió lanzar Bash conservando euid 0 dentro del contenedor. Después se identificó /opt/backups como un volumen compartido del host y se examinó backup.sh. Modificar el script permitió que la tarea de respaldo copiara la bandera del host al volumen visible desde el contenedor.

## Reconocimiento y enumeración

El escaneo inicial con Nmap se ejecutó sobre 10.66.146.79 con detección de versiones, scripts predeterminados y los 100 puertos más comunes. Aparecieron 22/tcp (OpenSSH 7.6p1, banner Ubuntu) y 80/tcp (Apache 2.4.38, Debian). La respuesta HTTP indicó PHP 7.4.3 y el título dogcat.

Gobuster sobre la instancia inicial encontró /cats/ (redirección), cat.php, flag.php e index.php. La página principal ofrecía enlaces dog y cat. La selección de dog mostró una imagen bajo dogs/.

## Análisis de la aplicación

La fuente leída mediante php://filter mostró que index.php:

1. Define containsStr con strpos.
2. Usa el valor de ext si está presente; de lo contrario, agrega .php.
3. Comprueba únicamente si view contiene dog o cat.
4. Concatena view y ext directamente en include.

Por eso una ruta como dogs/../../../../etc/passwd satisface la prueba de subcadena y sale del directorio de imágenes. Enviar ext vacío evita que se agregue .php. El filtro php://filter/convert.base64-encode/resource permitió inspeccionar el código fuente sin que PHP lo ejecutara.

## Acceso inicial: LFI y log poisoning

Se leyó /etc/passwd para confirmar el traversal y se recuperó el código de la aplicación. La primera bandera estaba en flag.php y la segunda en /var/www/flag2_QMW7JvaY2LvK.txt.

Después se envió código PHP en el User-Agent. La primera petición solo escribió ese encabezado en /var/log/apache2/access.log. La ejecución ocurrió en una petición posterior, cuando la aplicación incluyó el registro por medio de LFI. El comando de prueba whoami confirmó www-data. La técnica permite ejecución de comandos, pero no crea una sesión SSH ni una shell interactiva.

## Escalada dentro del contenedor

La enumeración SUID encontró /usr/bin/env. La ejecución de /usr/bin/env /bin/bash -p -c id devolvió uid 33 (www-data) con euid y egid 0 (root). Esto confirmó privilegios root en el entorno del contenedor, no por sí solo en el host.

La tercera bandera se leyó como root dentro del contenedor desde /root/flag3.txt. getcap no estaba instalado; el estado de /proc/self/status mostraba CapEff y CapPrm vacíos, por lo que la vía confirmada fue el SUID de env.

## Escape al host por el volumen de respaldo

/proc/mounts mostró /opt/backups montado sobre un sistema de archivos del host con escritura. Allí se encontraron backup.sh y backup.tar. El script contenía:

~~~bash
#!/bin/bash
tar cf /root/container/backup/backup.tar /root/container
~~~

Con los privilegios de root dentro del contenedor se añadió una línea al script para copiar /root/flag4.txt del host a /root/container/backup/flag4.txt. La ubicación de destino correspondía al volumen compartido visible como /opt/backups dentro del contenedor. Una ejecución posterior de la tarea de respaldo creó /opt/backups/flag4.txt, que se leyó mediante la vulnerabilidad LFI. Esa lectura confirmó la cuarta bandera y el acceso al archivo del host.

## Evidencia de cierre

- Fuente PHP de index.php recuperada mediante el filtro base64.
- Respuestas de cuatro banderas recuperadas en la instancia final.
- whoami confirmó www-data durante ejecución inicial.
- id confirmó euid 0 dentro del contenedor tras usar /usr/bin/env.
- /proc/mounts confirmó el montaje de /opt/backups.
- backup.sh mostró la línea añadida y la copia de la cuarta bandera al volumen compartido.
- La lectura de /opt/backups/flag4.txt confirmó la bandera final.

Los valores literales de las banderas se omiten de este repositorio público y se conservan en el archivo local privado.
