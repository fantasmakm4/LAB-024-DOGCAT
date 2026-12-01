# Reconocimiento — LAB-024 DogCat

## Identificación

- Sala: TryHackMe DogCat
- IP inicial enumerada: 10.66.146.79
- IP de la instancia final: 10.65.128.55
- Herramientas: Nmap, curl, Gobuster
- Nota: la instancia se reinició y cambió de IP. El escaneo Nmap y Gobuster registrados abajo corresponden a la IP inicial; las pruebas LFI, escalada y banderas se completaron en la IP final.

## Nmap

Comando usado:

~~~bash
nmap -Pn -sC -sV --top-ports 100 10.66.146.79
~~~

Resultado observado:

| Puerto | Estado | Servicio y versión |
|---|---|---|
| 22/tcp | Abierto | OpenSSH 7.6p1 Ubuntu 4ubuntu0.3 |
| 80/tcp | Abierto | Apache httpd 2.4.38 (Debian) |

El encabezado HTTP reveló PHP/7.4.3. Nmap identificó la máquina a partir del banner SSH como Linux/Ubuntu. No se conserva un escaneo completo de todos los puertos.

## HTTP y contenido visible

La página raíz devolvió HTTP 200 y el título dogcat. El código HTML presentó dos enlaces:

- /?view=dog
- /?view=cat

La selección dog cargó dogs/8.jpg. La diferencia entre la ruta solicitada y el contenido incluido llevó a revisar el parámetro view.

## Gobuster

Comando usado:

~~~bash
gobuster dir -u http://10.66.146.79 -w /usr/share/wordlists/dirb/common.txt -x php,txt
~~~

Hallazgos útiles:

| Ruta | Estado | Observación |
|---|---:|---|
| /cats/ | 301 | Directorio de imágenes |
| /cat.php | 200 | Archivo PHP |
| /flag.php | 200 | Respuesta vacía al solicitarlo directamente |
| /index.php | 200 | Aplicación principal |
| /.htaccess, /.htpasswd, /.hta | 403 | Acceso denegado |

Gobuster enumeró la instancia inicial antes del reinicio. El parámetro LFI y las banderas se comprobaron de nuevo en la IP final.

## Decisión de siguiente fase

La aplicación aceptaba valores dog y cat en view y cargaba contenido relacionado. La inclusión de index.php confirmó que el parámetro controlaba la ruta. Se pasó a comprobar traversal, lectura de archivos y el valor ext.
