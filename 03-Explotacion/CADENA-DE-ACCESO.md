# Cadena de acceso — LAB-024 DogCat

## 1. Confirmar traversal

La validación de la aplicación solo buscaba la subcadena dog o cat. El prefijo dogs/ mantuvo esa condición verdadera, mientras que los segmentos ../ salieron del directorio de imágenes. Al pasar ext vacío, la aplicación dejó de añadir .php.

La lectura de /etc/passwd confirmó que el traversal llegaba a archivos locales.

## 2. Leer el código de la aplicación

El filtro php://filter/convert.base64-encode/resource permitió recuperar la fuente de index.php como texto codificado. Al decodificarla se observó la secuencia containsStr(view, dog/cat) y luego include(view + ext).

La condición no valida que la ruta final permanezca dentro de dogs o cats. Las entradas parciales resultan suficientes para llegar a archivos arbitrarios.

## 3. Recuperar las dos primeras banderas

- La fuente de flag.php reveló la primera bandera.
- El archivo /var/www/flag2_QMW7JvaY2LvK.txt contenía la segunda.

Los valores exactos se encuentran solo en 05-Evidencias/privado/BANDERAS-LOCAL.md, archivo excluido de Git.

## 4. Envenenar e incluir el registro

Una etiqueta PHP enviada en el encabezado User-Agent quedó escrita en access.log. La petición con ese encabezado no ejecutó el contenido por sí misma. Una segunda petición usó la LFI para incluir /var/log/apache2/access.log; entonces el intérprete procesó el bloque PHP y se ejecutó whoami como www-data.

Este paso convirtió lectura local en ejecución de comandos bajo la cuenta del servicio web.

## 5. Confirmar el alcance

Se inspeccionaron los binarios SUID y se encontró /usr/bin/env. La invocación con Bash en modo privilegiado devolvió uid=33(www-data), euid=0(root), egid=0(root). Esto proporcionó root en el contenedor y permitió leer la tercera bandera.

El acceso a root dentro del contenedor no significaba automáticamente acceso al host. Para la última etapa se revisaron los montajes.

## Resumen de la cadena

~~~text
view + ext inseguros
        ↓
LFI por traversal
        ↓
PHP en User-Agent → access.log
        ↓
Incluir access.log por LFI → ejecución como www-data
        ↓
SUID /usr/bin/env → root dentro del contenedor
        ↓
Volumen /opt/backups y script de respaldo
        ↓
Lectura de la bandera del host
~~~
