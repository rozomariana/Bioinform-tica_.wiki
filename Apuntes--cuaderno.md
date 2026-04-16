[Regular Expressions - Bioinfo_UR](https://github.com/paula-torres/Bioinfo_UR/wiki/01_Regular_expressions#regular-expressions-expresiones-regulares)
# Apuntes de Bioinformática y Linux

---

## CLASE 1 - Introducción a Linux y Sistemas Operativos

### Sistema Operativo Linux

Linux es un sistema operativo de código abierto. Sus componentes principales son el kernel (el cerebro del sistema), el compilador, el intérprete gráfico, el procesador y la memoria. La capacidad de trabajo incluye lo sólido (hardware), lo que rota (procesos), el procesamiento de datos y lo que renta la generación.

El terminal de Linux usa Bash como lenguaje, y el editor de texto predeterminado puede ser personalizado. Los archivos de configuración del shell (como `.bashrc`, `.zshrc`) se usan para definir variables de entorno y personalizar la terminal.

**Tipos de sistemas operativos:**

- Debian, Fedora, fuse, others.
- Mac usa código abierto y tiene su propia estructura de poder.
- Windows usa código abierto (Visual) y programas privativos.
- Android usa código abierto y vivales.

**Relación con otros entornos:**

Linux se comunica con el exterior y el interior. Los sistemas como macOS, Windows y Android tienen distintas formas de manejar los programas de visualización.

---

## CLASE 2 - Conceptos de Genómica

### Terminología básica

**EFF (Effective):** Es la unidad más grande de la red.

**GTF (Gene Transfer Format):** Formato que contiene la información de los genes.

**FAMA:** Es la información de la transcripción, el ADN, proximal, describe el valor de regiones de secuencias. El formato varía y la cantidad de reformatado puede terminar siendo enorme.

**ID:** Integración del ADN con otras secuencias.

**Cromosoma:** La integración del ADN con combinaciones.

**Ensamblaje del genoma:** Molécula de ADN, Molécula di Homo, Mi-C, Micro filia, delta, Permite unir la cromosoma y construir una lámina de trozos, puede fragmentos, puede acortarse, puede fragmentarla.

**Cromosomas:** Evaluación.

### Aparato de Secuenciación

La secuenciación es el proceso de obtener la secuencia nucleotídica de un fragmento de ADN. Existen diferentes plataformas de secuenciación con distintas características.

**EFF:** Información de anotación, profundidad de regeneración. Fue celular y luego lo pasó a GTF.

**GTF:** La diferencia es menor información. Tiene menos información. Transferencia en formato GTF y luego lo pasó a GFF.

**VCF (Variant Call Format):** Índex y formato. Cuando no hay índex, no es el cromosoma. Cuando hay índex, me indica la posición. 

```
O/P = Homocigoto C/C
A/D = Heterocigoto T/C
```

**Cuando no hay índex**, no es el cromosoma. A veces indica posición normal y frontal.

```
#CHROM  POS  REF  ALT  QUAL  FILTER  INFO  FORMAT
GT:DP:GQ  0/0:5:80
```

---

## CLASE 2 (continuación) - Expresiones Regulares

### Conceptos de Expresiones Regulares

Las expresiones regulares son patrones que representan una variedad de caracteres. Se usan para buscar, filtrar o reemplazar texto en archivos de forma eficiente, porque evitan tener que revisar el texto manualmente.

**Wildcard:** Carácter especial que representa una variedad de caracteres específicos. Se usa en terminales, en Excel y también con regex.

**flag:** Durante el proceso de cada marca o no.

**o (sem):** Alineador reside en una estructura de referencia.

**Expresiones regulares:**

```
.          Cualquier carácter (excepto espacio)
[E,I,*)]   Buscar completo teniendo para: sea_col_tbl
\(E^,I*)   Buscar completo teniendo para: sea_col_tbl
```

**Ejemplos de uso:**

```bash
# Solo selección
^         Inicio de línea
$         Final de línea

# Wildcard
*         Del entero anterior todo lo que halle
.*        Cualquier carácter cualquier número de veces
```

### Expresiones Regulares - Metacaracteres

```
^     Primera línea
\W    Primera letra
\w    Letras, números y "_"
\W    Última letra
```

Estos metacaracteres se usan en combinación con herramientas como `grep`, `sed` y `awk` para buscar patrones en archivos.

Para repasar estas expresiones:

```
\      Escapa o puede simplemente colocar el carácter
+      Todo lo que la anterior, tanto que no sea lo indicado
```

**Clases de caracteres:**

```
\s    Cualquier carácter que sea espacio
\d    Dígitos numéricos
\t    Tab
\n    Carácter de retorno y carácter de fin de línea
\r    Carácter de retorno y carácter de fin de línea
```

**Cuantificadores:**

```
?     Para reparar estas, luego se modifica con $
```

**Expresiones regulares (grupos bajo):**

```
Find:   —
Repite: —  (No selecciona espacios)
```

---

## CLASE 3 - Bases de Datos en Bioinformática

### Tipos de bases de datos

**Bases de datos primarias:** Son una base de datos que contiene datos crudos. Sin cambiar modificaciones, el nivel de calidad, contiene información de secuencias.

**Base de datos secundaria:** Se construye a partir de datos primarios ya procesados, interpretados y que incorporan un nivel de secuenciación de información de investigadores, el año y los investigadores que obtuvieron dicho documento.

**Ventaja:** Disponibilidad de compartir información, positivos de trabajos e investigaciones, y además evitar redundancias o fallos en el tamañado e investigación.

**Desventaja:** No se facilita la actualización, no es fácilmente accesible a información biológica, que la adicional, no se sabe quién quiere (sin necesidad o búsqueda) la remitente va.

### Bases de datos importantes

**NCBI (National Center for Biotechnology Information):** Es una plataforma de descubrimiento y análisis de información biológica.

- `NCBI` tiene factores de transcripción, proteo parcial (no requiere completarla).
- Reconocer que si la proteína no está disponible, se puede obtener a través de otras fuentes.

**ENN - EAT (EMBL-EBI):** Una base de datos con fecha de publicación, fecha de recolección de muestras y otros metadatos.

**UniProt:** Base de datos de proteínas.

- `UniProtKB` contiene la base de datos más completa de proteínas.
- `Unit Prot` = número de entrada.
- Proteoma: (1) Base de datos secundaria. (2) Total del proteoma de saccharomyces cerevisiae.
  
**Para llegar a una proteína en UniProt:**

1. Nombre de la proteína (puede ser incierto).
2. Ingreso a UniProt.
3. Proteína buscada, litreado, érase mi proteína.
4. Aparecen base de datos de proteínas.
5. Filtrado, luego download.
6. Pero no la descarga entera; solo muestra.

### DDBS - Herramienta para descargar

**DDBS** es una herramienta de terminal para descargar enfermedades (es muy inteligente pero y la información).

**Opciones:**
- Opción A: lectura contra el recurso del reverenciador.
- Opción 4: Para acceso a información del reverenciador.

**JGA:** Información sensible (de experimentos, pacientes) = información que no solicitud.

**Opciones de descarga de archivos:**

```bash
Option 1: Anotate
Option 2: Klimaparanoi
Option 3: Batch
Option 4: Abrir archivo filuro / Acopio codigo caracterizado
Option 5: Retrieve
Option 6: Gub archivo filuro / Acopio codigo caracterizado
Option 7: Found a luego doy Retrieve records for a VCF
         = Todo lo se vende en un mismo archivo
```

---

## CLASE 4 - Terminal Linux y Bash

### Comandos básicos de Linux

El terminal de Linux se accede con Bash. El directorio de trabajo inicial es `$HOME` (también llamado `~`). La fecha de abrir el terminal se puede ver con comandos del sistema.

**Mac:** `bash`
**Terminal:** `bash`
**Shell:** Ninguno; vario lenguajes.

```bash
ls          # Listar archivos y directorios
ls -lh      # Listar con tamaño legible para humanos
cd          # Cambiar directorio
cd ..       # Directorio anterior
cat         # Mostrar contenido del archivo (de poco a poco o puede también [sort])
less        # Muestra el dos poco a poco
head        # Primeros de página
tail -> Pie de página
pwd         # Directorio actual
mkdir       # Hacer directorio
cd ~        # Home
chil L -> clear
rm -rf      # Remover directorio (vacíos)
rmdir       # Remover directorio (vacío)
```

**Comandos adicionales:**

```bash
history     # Todos los comandos que he corrido
man         # Manual del comando desconocido
help        # Manual del comando desconocido
mv          # Mover o cambiar nombre
cp          # Copiar
echo        # Define una variable o la llama
unzip       # Para archivo .zip, lo descomprime y coloca nombre original del archivo
```

**Redirección:**

```bash
>     # Redirigir (crea o sobreescribe archivo)
>>    # Une la información de una en otro documento ya definido
```

### Código de acceso al Bash

El Bash usa expresiones para hacer referencia al inicio de variables, grupos de caracteres, y patrones de búsqueda.

```
\ = Alt (o)
```

**Expresiones regulares en Bash:**

```
^(\W+\W)(\S)(\W+)(\S+)(\W+).*
       5to
       4to
       Rdo
       (1d)(Wt)
       (2
       f2
```

**Secuencia y Código:**

```
\1/2/4/5  = código      Genera sp
            Enero sp
```

**Explicación:** Primea nla → es utilizar una secuencia muy seguida.

```
= \\ (Alt{or)
Final
Converso
```

**Reemplazar con expresiones regulares:**

```
\(<\S+)\S+(\W+)\S+(\W+).*
         → \1
         {2 - \3}
Explicación: Primea nla
```

### Actividades de práctica

**Actividad 1:**

```bash
# Descargar y descomprimir
rm Multhmm*    # No es un directorio
mkdir -r Directorio
```

**Actividad 2:**

```bash
cp -r archivo    dirección_final
# No descomprimirlo
mv ~/Downloads/faita_files
```

**Actividad 3:**

```bash
echo "Hell is-other people" > Sartre.quote.txt
```

**Actividad 4:**

```bash
mv     # Para mover y a la vez cambiar nombre
mv Archivo    Dirección/newname
```

**Actividad 5:**

```bash
# Debo estar en la carpeta Archivo:
cp *.036.* /Users/Guest/Downloads

# Debo estar afuera del directorio / carpeta:
cp -r faita_files dirección
```

**Tarea:** Buscar cómo copiar varios archivos según varios patrones:

```bash
cp *.096* *.087* *.064*    dirección_final
```

---

## CLASE 5 - Permisos, SSH y Herramientas de Red

### Permisos en Linux (chmod)

Los permisos en Linux determinan quién puede leer, escribir o ejecutar un archivo o directorio. Se representan con un sistema octal o simbólico.

```
chmod  700    → Queda así por conexión remota y puede compartirla
chmod  400    → Solo tú
```

**Dirección IP de SSH:**

```bash
ssh -i llave  -p 53 841
# La llave debe estar en Home
```

**Estructura de permisos:**

```
rw - r - r
↓     ↓    ↓
Admi  Usuano  Externo
```

**Tabla de permisos:**

```
rw  → Escribir
x   → Ejecución
rw - r   →  Administrador  /  Usuano  /  Externo  /  Próstamos
           y               =  Permisos
```

### Herramientas de red

```bash
whoami              # Dirección IP del computador
google cloud        # Centro información (personaje) Torres
(Porhuones) Piñas
```

**Red:**

```bash
# Herramientas de red
net-tools
→ relación con nuestro computador, ok en computador
```

### Comandos de conexión remota

```bash
# Conectarse a un servidor remoto
ssh -i llave -p puerto usuario@servidor

Q → Salir de less
sbatch → Correr
sbatch x → Salir de nano
sacc → Yerba
squeu → Revisa
```

---

## CLASE 6 - Formatos de Archivos y Herramientas de Texto

### Formato BED

El formato `.bed` es un formato de texto delimitado por tabulaciones para definir regiones genómicas. Los valores están medidos en pares de bases.

```bash
wc -l musculoi.bed    # Cantidad de líneas
```

### Sistema de bytes

```
8 bits = 1 Byte (b)
01011100

1000 (b) = 1 Kilobytes

wc -c musculoi.bed    # Tamaño en cantidad de bytes

ls -lh     # Legible para humano
```

**Permisos de archivos (formato):**

```
rw - r - r
↓    ↓    ↓
Admi Usuano Externo
```

### AWK - Herramienta de procesamiento de texto

`awk` es una herramienta muy poderosa para procesar y revisar archivos de texto. Funciona como un loop: recorre cada línea del archivo y aplica las instrucciones definidas.

```bash
# Imprimir el número de columnas y salir
awk -F "\t" '{print NF; exit}' Archivo
                    ↓        ↓
               Número de  columnas

# Imprimir el número de líneas
awk 'lepb' {print NR}' Archivo
                   ↓
               Número de líneas

# END → Solo lo imprime hasta el final
```

**Ejemplo con contador:**

```bash
count = $(seq -s " " 2 210)  # condición

for i in $(count); do
    echo $i > "hle"
done
```

### Sudo

```bash
sudo              # Permisos del administrador
sudo apt install  # Instalar paquetes
```

---

## CLASE 7 - BLAST y Alineamiento de Secuencias

### BLAST (Basic Local Alignment Search Tool)

BLAST es una herramienta bioinformática que compara una secuencia query contra una base de datos de secuencias para encontrar regiones de similitud. Es el alineamiento local más usado en bioinformática.

**Conceptos clave:**

- `blast` — Abrir → lo que quiero comparar, leer el capítulo antes de usarlo.
- `blast` (tipo) = una tabla/comparación de secuencias, interpreta estadísticas.
- Longitud del alineamiento, interpreta estadísticas.

**Parámetros de BLAST:**

```
blastn       → nucleótidos
blastp       → proteínas
blastx       → nucleótido vs proteína
tblastn      → proteína vs nucleótido traducido
tblastx      → nucleótido traducido vs nucleótido traducido
```

**Resultados de BLAST:**

- `query_result` → lo que yo estoy analizando muy severidad.
- `blast x` → nucleótido contra base de datos de proteínas.
- Proteínas: (1) Proteínas secuencias. (2) Total del proteínas de saccharomyces cerevisiae.
- Cromosoma → Amino acids → Amino acids → go to: porque.
- Cromosoma → Amino acids → go to.
- Download → pero no la descarga entera, solo muestra.

**Parámetros de puntuación (BLAST score):**

```
E-value:        Probabilidad de que el resultado no coincida, a mayor mejor.
bit score:      Cantidad de bases que el resultado sí coincide.
Mismatches:     Cantidad de bases que no coinciden.
Longitud de alineamiento:  Qué tanto se compara. También conocido como Ident mejor.
```

**Barcoding:**

```
q short     = donde inicia
q end       = donde termina
Barcoding: Secuencias conservadas, Referencia diferente en especie, fbf
Barcoding ep = Mismo parámetro
```

**Taller:** Plantar diferente en especie.

### Árbol Filogenético (NJ - Neighbor Joining)

El árbol NJ es una técnica de diferencia de la base de secuencias y máxima semejanza evolutiva.

```
*qint = alineamiento (por carácter n \(E^,I*))
        (excepto espacio)
*dnd  = árbol igual árbol por distancia = relacionar el alineamiento pero
        no es para escáneres.
```

**Muscle:** Se obtiene un árbol filogenético.

**Tarea de árbol:**

1. al view
2. Fugitree (Para visualizar alineamientos comparar el alineamiento de Clustral y Muscle)
3. Revisar los alineamientos (archivos). Mueve-fuma referencia: sin (revisa/sale/arch/revocación)
4. Hacer arboles y visualizarlos (archivos)

**sed** reemplaza `\(S/>\(E^,I*)\)` - cualquier carácter n \(E^,I*)\).

---

## CLASE 8 - grep, sed y Herramientas de Búsqueda

### grep - Búsqueda en archivos

`grep` es una herramienta de búsqueda de texto que permite encontrar líneas en un archivo que coincidan con un patrón dado. Es fundamental para el manejo de grandes archivos de bioinformática.

```bash
# Uso básico
grep "patrón" archivo

# Opciones comunes
grep -Ag "patrón" archivo        # Busca también dentro del archivo
grep -v "patrón" archivo         # Muestra lo que NO coincide
grep -c "patrón" archivo         # Cuenta las líneas que coinciden
grep -E "patrón" archivo         # Usa expresiones regulares extendidas

# Mostrar el archivo
grep -Ag "*.f€Q40l*" "f€QA0E3-5][D-3]*" archivo
```

**Ejemplos prácticos:**

```bash
# Buscar en mi archivo (también renombra)
grep "ATTÉba" sanches.*

# Buscar un patrón con expresión regular
grep -Ag -E "fEQA0[s€go[A-S].* II" m

# Buscar algo con secuencia específica
grep -V "fEGAlos" "Segqlos" garpee
     = Filas después de segqlos garanece
     -E = extremadamente keva a extremamente keva a
     = Todo lo que no es legatos.

# grep y ATREBBII
grep -Ag "ATREBBII" *.Fo
```

**Combinaciones importantes:**

```bash
# grep con wc para contar
wc -l             # Cantidad de líneas
grep "patrón" | wc -l

# Localización de archivos
grep -Ag "*.f€QA0[s€g0[A-S]).* II" nombre_archivo = ubuntu a mi computadora
```

### sed - Sustitución en archivos

`sed` es un editor de flujo que permite modificar archivos de texto aplicando transformaciones. Su uso más común es la sustitución de patrones.

```bash
# Reemplaza la primera ocurrencia en cada línea
sed 's/chr/cromosoma/1' Archivo

# Reemplaza en todo el archivo
sed 's/chr/cromosoma/g' Archivo
                 ↓
            global = que lo moch-ligue en todo

# Opciones
/1   = solo en la primera línea
/global = que lo modifique en todo

# Eliminar en chrA, guardarlo en el mismo archivo
sed -E 's/A(chrA)guerdelo' archivo

# Editar con variables
V1 = (chrA)        = (284r2804)
V2 = (282r2814)
V3 = (284r25431)

chr1 [284r2804 282r2814 284r25431]
```

**sed con expresiones regulares:**

```bash
# Variables de referencia
echo "(chr1:284r2914)-(E0-9I+)-(E0-9I+)/V1_V2_\3"
                        ↓
                   (Ma Worker ira a buscar usar. Al primer línea, chr ^ número)
                   (Número de 0-9) y los demás números dominantes:
                   = Se pueden borrar porque en el numero llare → replore note llore.

# Expresiones regulares usadas
-E               # Expresiones regulares
-6               # Todo lo que sea (dir) nro: (número → número a fil.)
  + = todo lo anterior   )
  - = (formará - (número 0-9) + todo lo) demás número → y los demás dominantes
```

---

## CLASE 9 - GitHub y Control de Versiones

### GitHub

GitHub es una máquina virtual - es git + otro lenguaje. Se accede con un correo (`@gmail.com`). Tiene muchas ramas.

```bash
git init -b main       # Inicializar repositorio con rama main

git init     # Inicializar repositorio
             # Plated pesa dentro de git en otro lenguaje

is -a        # Para visualizar: Carpeta oculta (puede que no estén publicadas)
             # en la carpeta → cambio que abrespago por más trabajen público en
             # (b) (domini)  con la cambio que abrespago por más trabajen público en
             # volver: en cual repositivo trabajar a que reinvicarpagos

git add ArchivoLeam.txt    # Para verde, se agrego al repositorio pero
                           # Para verde (top per cambia → repo
git add     ArchivoleAm.txt    # Para verde, se agrego al repositorio
git status       # Para revisar n era habito o no.
git commit       # Punto verde de verde (hace commit al repositorio)
git clone link   # Descarga todo el repositorio
git push.        # Descarga todo el repositorio
```

**Panel dinámico:** Donde está el ambiente de cualquier trabajo.

```bash
ILLUMINA: +Nucletechado + lavado + frobo
          → Reciclade NO EN Tiempo real
          → Para no pronunciado → Para NO Literaro
```

### Control de versiones

```bash
# Control (his M.)  [Tiempo real]
#   Preview de todo lo que se está haciendo.
```

---

## CLASE 10 - Python para Bioinformática

### Introducción a Python

Python es el lenguaje más usado en bioinformática. Se puede usar desde la terminal, en Jupyter notebooks, o en scripts `.py`.

**Tipos de datos:**

```python
# Loops y estructuras
loops    # For, while
Vector   # Elemento lineal
matriz:  # Análisis numéricos, montacomo y vectorial
linti:   # Unión de vectores
dataframe: # Tabla
            datos de tipuenvencia pólika Temperatura  20, 25, 30 o
```

**Tipos de estructuras:**

```python
For     while    if
```

**Dataset:**

```python
localidad  arcinco
      link
```

### For y While en Python

**For loop:**

```python
x = -1, 10
results:
10 20 30 40 50 60 70 80 ro
obs.

for C: in x {
    result = c(result, i * 10)
}
# Con result:
# No se muestran multiplicaciones sino
# cambiar de número y  n, dependencia.
```

**While loop:**

```python
x = -1
while (x < 30) {
    par (guide (x, 30), "le falta para llegar a 30 4"), dep.
    can → base de data
    X   → X + 1
}
```

### Funciones en Python (apply, lapply)

```python
# apply
apply        # Trabajo con unitaria
lapply       = tabla e unitaria
apply (X, r, mean)   = Promedio de columnas

# lapply
lapply   # atraves de una función (recordar, dictar lo knave)

# Funciones relevantes
Func C (listo, colores, table)    # crea una tabla
apply
lapply
apply (lista, colores)
```

**Funciones de texto:**

```python
# snk (funciones básicas)
fnk L
fnk (my_lists, txt ':')
fnk C
    # Numbre que te guardas en el archivo
    # y luego del bajo
    # en otra página del file
    # Clones a allí se sube al archivo.

dnf C(txt >=  Número)    # Función que escribe columna-nombre
    end        <= Número

dnf lent    # Función, forma columna-nombre
            # Renderizo en esta en el rango

cat - F2    # Archivo   Formato = columna 2
   tv = tabulación
   cambio y resta formato y nombre  = columna 2 y nombre.
   dN diversity  < elección formando es tres
               columna nueva convertir booleano  Fat9 o treu.

dN diversity  < - dNdiversity  (-
    ↓
Efectivamente la combinación que (
encidad en otra.
```

### Pandas y análisis de datos

```python
# Tarea: Mover al capítulo anterior de alineamiento
# leer 2 arregla contenido tener
# leer 2 archivos → 24 marzo: matters 24 matrices
# matrices, tipo markdown → mates al wk
# atender en reposilario → mates al torred al wk
# genera, toma de diversidad entre
# Recombinación, otros.
```

---

## CLASE 11 - AWK Avanzado y Análisis de Secuencias

### AWK para análisis de secuencias

`awk` es una herramienta especialmente poderosa cuando se usa con archivos de secuencias biológicas. Permite calcular estadísticas sobre secuencias nucleotídicas o proteicas.

```bash
# Para alinear mi secuencia - los completa sin que tenga
# el pasado en LS los a > 1 de un falso
# es mejor nutrirlo con awk

awk '1/n >/ *I05/{p=1; printf "\n/s\n" $0;
                  next} {p=0} {printf "I9n", next} {printf "I1n", merf}'

# Explicación:
# awk '1/n >/ *I05/...' archivo
# Tarea: alinear (40)
# grep -P=0 > (2S) > En2 ] * I05.??(2=\n* garanea into, fuera (toi)
```

**Calcular longitud de secuencia:**

```bash
# En un archivo solo la longitud dos usuarios
# Para ello estar en LS → alguair (cowr)
# Extra el film o → la secuencias (cowr)
# → alguair (Columna) + también enlace link

# parcialto: calcular la longitud los contenidos del archivo
# awk '13 la longitud'

awk 'f13 ~ /chrI/ > $f2 > A5 {
    columna = $1           # columna 1
    awk '13 longitud. awk '13 longitud. awk  
    columna 3 (inicio) → $f2
    > A5 → columna 2 (elemento)' archivo
    
# Ejemplo
= mean = grep              # parámetro
$1 = columna 1 + Parámetro
}

awk '1f4 ~ /chr1/ $f2 $f3-$f2 > A0' Archivo
awk '1f9' ~ /chr1/ $f2 $f3-$f2 > A0' Archivo
```

**Solo muestra de la columna A y a 2:**

```bash
awk '{print "$1" ~ /chr1/ $f2 $f3-$f2}' Archivo
```

### Cálculo de longitud con AWK

```bash
# Lo mueve de la columna A la columna A y a 2
awk '{print $1}' ~ /chr E 1-2} | lo cromuleno A y a 2
    grep
    awk '1f4' ~ /chr1/ $f2 $f3-$f2 > A0
    awk '{BEGN{S=0};
         BEGN: Hagalo dl el mismo
         ciclo para cada línea.
         ENP.
         awk 'mean = i($NP it]_{S=0}; ($S=(62-R)}, END{print S/NR}' Archivo
                   ↓         ↓             ↓
                 fona      NF = 14       Números
                           Suma lo recibe de fil.
                           (R2 - RS) → obtiene a fil.
                           END
```

**Longitud promedio de la secuencia:**

```
= 14
S = in \g = 14

/ \logi_g = 14
S = in (g, c)p
    / (end g,  (nose Re)
    S = L ___ I⁴²
```

---

## CLASE 12 - Sanger, Formatos de Secuenciación y Filogenética

### Sanger Sequencing

La secuenciación Sanger permite tener copias de moléculas biológicas (electroforesis) usando fragmentos, para un gen específico o secuencia. Por su tamizado y borrado, elemento y por identificar especies y secuencias cortas.

```
Sanger:   Batel in grep incluirlo     Permite tener copias de
           hit con sendel el juntos, t por electroporoni capilar
           fecho y borado    Fragmentos, secuencias cortas
→ Para un gen específico o secuencia
→ Reversas → Primer 3' secuenciación primera (Formara + reverso)
  500 a 1000 pb.
→ Anal identifar species
  y secuenciación primer $1 reverso

Forward → 2G-ITSF—
→ luego se hace una seqüencia con tanto 5' 
  y secuenciación primer $1 reverso
→ Hay secuencia a base del prueba y ruido al inicio.

N → cuando hay interferencia entre secuencia.
```

**Parámetros:**

```
.abi = Bravo = Vivali en genesis.
L = Forward.
H = Reverso.
I = Reyes.
X2 → cuando hay interferencias entre, ruido al inicio.
```

**Tarea:** Leer artículo.

### Archivos de secuenciación

Los archivos de secuenciación tienen distintos formatos según la plataforma usada:

```
Archivos:
1. .abi → Archivo prima (virtuale)
   ITO:
      .pluta
      .din        → vivalizacion
   
2. Archivos → matchen con:
   .phy
   fol-cat
   .nex          →     .nex
   
3. mathnez con:
   .phy
   fol-cat
   .nex
   .ney    →  IQ tree
```

---

## CLASE 13 - VIROLOGY y Análisis de AWK Avanzado

### Análisis de AWK en datos de virología

Los datos de virología se pueden procesar con herramientas de Linux/bash para extraer información relevante de archivos de secuencias.

```bash
# Columna 1 = columna principal
# Calcular la longitud
# awk '13 longitud. awk '13 longitud.

awk 'f13 ~ /chr1/ & f2 > 15 {    # contenido a extraer link
    columna 3 (inicio) → f2
    > 15 → columna 2 (elemento/secuencia)
}'

# Parámetros para VIROLOGY
# → Para cada archivo los → alguair (Cowr)
# → Extra el film o → la secuencias (cowr)
# → alguair (Columna) + también enlace link

# Ejemplo en el archivo
# $1 = columna 1
# $2 = columna 2  
# $f1 ~ /chr1/ → aditional mente

# Parametro
$1 = columna 1 + Parámetro

awk '1f4 ~ /chr1/ $f2 $f3-$f2 > A0' Archivo
awk '1f9' ~ /chr1/ $f2 $f3-$f2 > A0' Archivo
```

---

## CLASE 14 - R y Bioinformática

### R para análisis bioinformático

R es un lenguaje de programación especialmente útil para el análisis estadístico y la visualización de datos biológicos.

**Tipos de datos en R:**

```r
# Vectores, matrices, data frames
vector     # Elemento lineal
matriz:    # Análisis numérico
linti:     # Unión de vectores
dataframe: # Tabla de datos

# Ejemplo de data frame
datos de tipuenvencia política: Temperatura 20, 25, 30 o
```

**apply y lapply:**

```r
apply        # Trabajo con unitaria
lapply       # = tabla e unitaria
apply (X, r, mean)   # = Promedio de columnas

# lapply = atraves de una función (recordar, dictar lo knave)
# Frecuenda = tapply (lista, colores, hable) [crear una tabla
# Frecuence = lapply (frecuentar, dichar lo krave]
```

**Loops en R:**

```r
# For
For:
x = -1, 10
results:
10 20 30 40 50 60 70 80 ro
obs.

for C: in x {
    result = c(result, i * 10)
}

# While
x = -1
while (x < 30) {
    par(guide(x, 30), "le falta para llegar a 30 4")
    can → base de data
    X <- X + 1
}
```

**Funciones útiles en R:**

```r
head(datos)          # Primeras filas
                     # 3 maneras de descargar: ui
                     # can → base de data
                     # X → X + 1

# cambiar nombres de columnas
colnames (datos) <- c("Numero", "X", "coloración")

# Coloration: p no debita | = número y/espacio

# Lista_colores = list(C)
# for i: in level (localidad)) {
#    lista_colores[[i]] = list(C)
# }
# Tuco in level (localidad))  {
#    lista_colores[[i]] = i; select = coloración
# }

for i: in level (localidad)) {
    lista_colores = lift (C)
    y = (list(E) (datos [localidad == i, select = coloración
    hubieron   (data.colores) [localidad = i; select = coloración) + 1) = only Armenia(i); y
}

# Bucle de i en la nivel de localidad.
# crear un subset y de la base de dato
# igual a i" y de la relación coloración
# 1 le sato los colores

# Armenia = 1 - Armenia
# error cada uno
# Conecta en una life

Conecta (linto, colores) = c (levif (localidad))
```

---

## CLASE 15 - Sanger Avanzado y Phylogenética

### Análisis filogenético avanzado

Los métodos de análisis filogenético permiten comparar secuencias y construir árboles que representan las relaciones evolutivas entre organismos.

**Métodos principales:**

```
blastn       → nucleótidos
blastx       → proteínas  
tblastx      → traducido
```

**Parámetros importantes:**

```
E-value:     → Probabilidad de coincidencia por azar (menor = mejor)
Bit score:   → Cantidad de bases coincidentes (mayor = mejor)
Identity:    → Porcentaje de identidad entre secuencias
Coverage:    → Cobertura de la alineación
```

### IQ-TREE y Análisis de máxima verosimilitud

```
IQ-TREE: Herramienta para construir árboles filogenéticos por máxima verosimilitud.
- Acepta múltiples modelos de sustitución
- Puede hacer bootstrap para evaluar soporte de los nodos
```

**Formatos de entrada:**

```
.phy     → Formato Phylip
.fasta   → Formato FASTA
.nex     → Formato Nexus
.nxs     → Formato Nexus alternativo
```

---

## RESUMEN DE COMANDOS IMPORTANTES

### Comandos Linux básicos

```bash
ls -lh          # Listar archivos con tamaño legible
cd ~            # Ir al directorio home
pwd             # Mostrar directorio actual
mkdir nombre    # Crear directorio
rm -rf nombre   # Eliminar directorio y contenido
cp -r src dst   # Copiar recursivamente
mv src dst      # Mover o renombrar
cat archivo     # Mostrar contenido completo
less archivo    # Mostrar contenido página por página
head -n archivo # Mostrar primeras n líneas
tail -n archivo # Mostrar últimas n líneas
wc -l archivo   # Contar líneas
wc -c archivo   # Contar bytes
echo "texto"    # Imprimir texto o variable
history         # Mostrar historial de comandos
man comando     # Ver manual de un comando
sudo apt install paquete   # Instalar paquetes
```

### Expresiones regulares y grep

```bash
grep "patrón" archivo        # Buscar patrón
grep -v "patrón" archivo     # Invertir búsqueda
grep -c "patrón" archivo     # Contar coincidencias
grep -E "regex" archivo      # Usar regex extendido
grep -Ag "patrón" archivo    # Buscar en todo el archivo
```

### sed - Sustitución

```bash
sed 's/viejo/nuevo/' archivo      # Primera ocurrencia por línea
sed 's/viejo/nuevo/g' archivo     # Todas las ocurrencias
sed 's/viejo/nuevo/1' archivo     # Solo primera ocurrencia
```

### AWK - Procesamiento

```bash
awk '{print $1}' archivo                     # Imprimir columna 1
awk -F "\t" '{print NF; exit}' archivo       # Número de columnas
awk '{print NR}' archivo                     # Número de líneas
awk 'BEGIN{s=0}{s+=$2}END{print s/NR}' arch  # Promedio columna 2
```

### Git

```bash
git init -b main              # Inicializar repositorio
git add archivo               # Agregar archivo al staging
git commit -m "mensaje"       # Hacer commit
git status                    # Ver estado del repositorio
git clone url                 # Clonar repositorio
git push                      # Subir cambios al repositorio remoto
```

---

*Apuntes en construcción - continuar agregando clases.*