# Evidencia pública sanitizada — LAB-024 DogCat

Las transcripciones siguientes resumen las salidas observadas. Se omiten los valores completos de las banderas y el registro de acceso crudo.

## Servicios iniciales

Escaneo sobre la instancia inicial:

~~~text
22/tcp open  ssh  OpenSSH 7.6p1 Ubuntu 4ubuntu0.3
80/tcp open  http Apache httpd 2.4.38 (Debian)
X-Powered-By: PHP/7.4.3
~~~

## Código vulnerable

La fuente de index.php confirmó que el sitio comprueba si view contiene dog o cat y luego incluye view concatenado con ext. Cuando ext no existe, el valor por defecto es .php.

## LFI y ejecución

- El traversal de view permitió leer /etc/passwd y rutas fuera de la carpeta de imágenes.
- Se recuperó la fuente PHP mediante php://filter.
- El User-Agent quedó escrito en access.log; incluir ese log mediante LFI ejecutó el bloque PHP y devolvió el usuario del proceso web: www-data.

## Escalada y montaje

~~~text
SUID observado: /usr/bin/env
Resultado de id: uid=33(www-data), euid=0(root), egid=0(root)
Montaje: /opt/backups con escritura desde el contexto comprometido
~~~

## Cierre

La cuarta bandera fue leída desde /opt/backups/flag4.txt después de que el script de respaldo la copiara al volumen compartido. Los valores literales de las cuatro banderas, las respuestas HTTP completas y los registros crudos se mantienen fuera del repositorio.
