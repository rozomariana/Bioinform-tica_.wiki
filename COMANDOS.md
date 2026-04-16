<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/MARIAN~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/MARIAN~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{text-align:center;
	vertical-align:middle;
	white-space:normal;}
.xl64
	{vertical-align:middle;
	white-space:normal;}
.xl65
	{vertical-align:middle;
	border:.5pt solid windowtext;
	background:#9BBB59;
	mso-pattern:black none;
	white-space:normal;}
-->
</style>
</head>

<body link=blue vlink=purple>


Comando   / Concepto | ¿Qué hace? /   Función | Ejemplo | ¿Cómo lo leo?   (Traducción simple)
-- | -- | -- | --
more | Muestra el contenido de un   archivo página por página. | more archivo.txt | Muéstrame el archivo poco a poco   en pantalla.
cat | Muestra todo el contenido del   archivo. | cat archivo.txt | Muéstrame todo el archivo   completo.
touch | Crea un archivo vacío. | touch nuevo.txt | Crea un archivo llamado   nuevo.txt.
vi | Editor de texto en terminal. | vi archivo.txt | Abre el archivo para editarlo.
mkdir   -p | Crea directorios incluyendo   subdirectorios si no existen. | mkdir -p /home/user/test/dir | Crea toda esa ruta aunque no   exista.
cd / | Navega al directorio raíz del   sistema. | cd / | Llévame al directorio principal   del sistema.
cd   test\ dir/ | Entra a un directorio con   espacios en el nombre. | cd test\ dir/ | Entra al directorio llamado   'test dir'.
tar | Comprime o empaqueta archivos. | tar -cvf archivo.tar carpeta/ | Comprime la carpeta en   archivo.tar.
gunzip | Descomprime archivos .gz. | gunzip archivo.gz | Descomprime archivo.gz.
unzip | Extrae archivos .zip. | unzip archivo.zip | Extrae el archivo zip.
bunzip2 | Descomprime archivos .bz2. | bunzip2 archivo.bz2 | Descomprime archivo.bz2.
&> | Redirige salida estándar y   errores a un archivo. | comando &> salida.txt | Guarda resultados y errores en   salida.txt.
which | Muestra la ruta donde está   instalado un programa. | which blastn | Dime dónde está instalado   blastn.
grep | Busca texto dentro de archivos. | grep 'gen' archivo.txt | Busca la palabra 'gen' en el   archivo.
sort | Ordena líneas alfabéticamente o   numéricamente. | sort archivo.txt | Ordena el archivo.
uniq | Elimina líneas duplicadas   consecutivas. | uniq archivo.txt | Quita líneas repetidas.
uniq -c | Cuenta cuántas veces se repite   cada línea. | uniq -c archivo.txt | Cuenta repeticiones de cada   línea.
wc -l | Cuenta el número de líneas. | wc -l archivo.txt | Dime cuántas líneas tiene el   archivo.
head -n1 | Muestra la primera línea del   archivo. | head -n1 archivo.txt | Muéstrame la primera línea.
tr | Reemplaza caracteres. | tr ',' '\n' | Cambia comas por saltos de   línea.
sed | Edita y reemplaza texto   automáticamente. | sed 's/A/T/g' archivo.txt | Cambia todas las A por T.
find | Busca archivos en un directorio   específico. | find . -name archivo.txt | Busca archivo.txt aquí.
ssh | Conectarse a un servidor remoto. | ssh user@server | Conéctate al servidor remoto.
scp | Copiar archivos entre   servidores. | scp archivo.txt   user@server:/home/ | Copia archivo.txt al servidor.
wget | Descargar archivos desde   internet. | wget https://ejemplo.com/file.gz | Descarga ese archivo aquí.
wget -O | Descarga un archivo con nombre   diferente. | wget -O nuevo.gz link | Descárgalo y guárdalo como   nuevo.gz.
wget -P | Descarga en un directorio   específico. | wget -P /home/user link | Descárgalo en esa carpeta.
awk | Procesa y analiza texto por   columnas con patrones y condiciones. | awk '{print $1}' archivo.txt | Imprime la columna 1 del   archivo.
gawk | Versión GNU de awk con funciones   avanzadas. | gawk '{sum+=$1} END {print sum}'   archivo.txt | Suma la columna 1 y muestra el   total.
BEGIN   (awk) | Bloque que se ejecuta antes de   procesar el archivo. | awk 'BEGIN {print   "Inicio"} {print $1}' archivo.txt | Primero imprime 'Inicio', luego   procesa el archivo.
END   (awk) | Bloque que se ejecuta al   finalizar el procesamiento. | awk '{count++} END {print count}'   archivo.txt | Cuenta líneas y al final muestra   el total.
-c   (argumento) | Opción que indica 'contar' en   varios comandos. | uniq -c archivo.txt | Cuenta cuántas veces se repite   cada línea.
for loop | Estructura que repite   instrucciones varias veces. | for i in 1 2 3; do echo $i; done | Para cada número, imprímelo.
seq | Genera secuencias numéricas. | seq 2 2 10 | Genera números del 2 al 10 de 2   en 2.



</body>

</html>
