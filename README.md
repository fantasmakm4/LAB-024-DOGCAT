![Portada FANTASMA — TryHackMe DogCat, LAB-024](04-Imagenes/LAB-024-DOGCAT.png)

# TryHackMe DogCat | LAB-024 | FANTASMA eJPT

Recorrido técnico de una inclusión local de archivos (LFI), ejecución de PHP mediante envenenamiento del log web, escalada dentro del contenedor y acceso al host por el volumen de copias de seguridad.

| Dato | Resultado |
|---|---|
| Plataforma | TryHackMe |
| Máquina | DogCat |
| Dificultad | Media |
| IP de la sesión final | 10.65.128.55 (dinámica) |
| IP de la enumeración inicial | 10.66.146.79 (instancia anterior) |
| Sistema observado | Servicio web Apache/PHP sobre Debian; banner SSH OpenSSH en Ubuntu; aplicación aislada en contenedor |
| Estado técnico | Completada: cuatro banderas recuperadas; la cuarta se leyó desde el volumen compartido |
| Validación de TryHackMe | No se conserva una captura del panel con la aceptación individual de las respuestas |
| Alcance | Servicios web y SSH de la instancia autorizada de TryHackMe |

## Descripción

DogCat expone una galería que incluye archivos a partir del parámetro view. La validación busca las cadenas dog o cat, pero el valor se concatena a include sin una lista de rutas seguras. El parámetro ext permite retirar la extensión automática .php. Esto habilita traversal para leer archivos y, al incluir el registro de acceso, ejecutar código PHP que se había introducido en el User-Agent.

La cadena continuó con el binario SUID /usr/bin/env para obtener euid 0 dentro del contenedor. Un directorio compartido con el host estaba montado en /opt/backups y contenía un script de copia de seguridad ejecutado periódicamente. Tras modificar ese script desde el contexto privilegiado del contenedor, la copia dejó disponible la cuarta bandera en el volumen compartido.

## Objetivo

Enumerar los servicios, encontrar la inclusión insegura, recuperar las banderas del sitio y del contenedor, y completar la ruta de escape hacia el host mediante el montaje de respaldo.

## Resumen de fases

| Fase | Hallazgo |
|---|---|
| Reconocimiento | En el escaneo inicial de los 100 puertos TCP más comunes se observaron SSH en 22/tcp y HTTP en 80/tcp. |
| Enumeración web | Gobuster encontró, entre otros, /cats/, cat.php, flag.php e index.php. |
| Acceso a archivos | El parámetro view permite traversal al satisfacer la comprobación parcial dog/cat; ext vacío impide que se agregue .php. |
| Ejecución inicial | El User-Agent se registró en access.log; al incluir ese log mediante LFI, PHP interpretó el bloque inyectado. |
| Escalada en contenedor | /usr/bin/env tenía bit SUID y permitió iniciar Bash con privilegios preservados. id confirmó euid 0. |
| Escape al host | /opt/backups estaba montado desde un área del host. El script backup.sh añadió una copia de la bandera del host al directorio compartido. |

## Hallazgos principales

- LFI por concatenación de entrada controlada a include.
- Validación de entrada por subcadena, que se omite con rutas que incluyen dogs o cats.
- Extensión controlada por el cliente mediante ext.
- Envenenamiento de log: el User-Agent se incorpora al log y el servidor lo interpreta al incluirlo como PHP.
- Binario SUID /usr/bin/env que permite conservar privilegios al iniciar Bash.
- Contenedor con volumen de respaldo del host y tarea periódica de copia con privilegios elevados.

## Lecciones y mitigaciones

- No construir rutas de include con parámetros del cliente. Usar identificadores cerrados que se asignen a rutas constantes.
- Resolver y validar rutas dentro de un directorio permitido; no confiar en comprobar subcadenas.
- Mantener los logs fuera de rutas que pueda incluir una aplicación y evitar procesar su contenido como código.
- Retirar bits SUID de herramientas que no los necesiten y revisar su efecto dentro del contenedor.
- No montar directorios del host con acceso de escritura desde servicios comprometibles.
- Ejecutar tareas de respaldo con permisos mínimos, rutas absolutas controladas y archivos de configuración no modificables por el contenedor.
- La IP del laboratorio cambia al reiniciar la instancia. Los resultados del escaneo inicial corresponden a la IP anterior; la explotación y las cuatro banderas se completaron en la IP final indicada.

## Archivos

- [Informe técnico](01-Informes/INFORME-TECNICO.md)
- [Reconocimiento](02-Reconocimiento/RECONOCIMIENTO.md)
- [Cadena de explotación](03-Explotacion/CADENA-DE-ACCESO.md)
- [Escalada y escape del contenedor](03-Explotacion/ESCALADA-Y-ESCAPE.md)
- [Evidencia pública sanitizada](05-Evidencias/publico/HALLAZGOS.md)
- [Comandos explicados](06-Comandos/COMANDOS.md)

Las banderas completas y cualquier evidencia cruda se guardan solo localmente en 05-Evidencias/privado/, excluida por .gitignore.
