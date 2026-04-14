# PIPELINE COMPLETO ILLUMINA: de Genoma de _E. coli_ 
* DESCARGA, 
* QC
* ENSAMBLAJE
* ANÁLISIS
<br>

---
<br>

# 1. Descargar
``module load sratoolkit/3.2.0``
``prefetch ERR008613``

<br>

---
<br>

# 2. Transformar el .sra a fastq

```#!/bin/bash
#SBATCH -p normal #Particion (cola)
#SBATCH -N 1 # Numero de nodos
#SBATCH -n 2 # Numero de nucleos
#SBATCH -t 0-00:5 # limite de tiempo (D-HH:MM)
#SBATCH -o salida.out # Salida STDOUT
#SBATCH -e error.err # Salida STDERR
#SBATCH --mail-user=mariana.rozor@urosario.edu.co #Direccion e-mail a donde notificar el estado del trabajo
#SBATCH --mail-type=ALL #Especifica que eventos notificar al correo (ALL, BEGIN, END, REQUEUE, FAIL)

module load sratoolkit/3.2.0

fasterq-dump ERR008613/ERR008613.sra --split-files```

<br>

---
<br>

# 3. Obtener archivos .fastqc.zip

``module load fastqc ``

``fastqc *name.fastq``

---

# 4. Descargar y revisar calidad

```scp -i bio.pt.pem -P 53841 bio.pt@loginpub-hpc.urosario.edu.co:/home/bio.pt/data/marianarozor/clases/ensamblaje/illumina/ERR008613_1_fastqc.zip /mnt/c/Users/Mariana\ Rozo/Downloads/```

```scp -i bio.pt.pem -P 53841 bio.pt@loginpub-hpc.urosario.edu.co:/home/bio.pt/data/marianarozor/clases/ensamblaje/illumina/ERR008613_2_fastqc.zip /mnt/c/Users/Mariana\ Rozo/Downloads/```

<br>

---
<br>

# 5. Visualizarlo

Archivos html: siempre se descargarn con los archivos adicionales porque aasi funcionan ademas eesto se pueden modificar en lenguaje yava  
Cuando analizamos las imagenes y graficos las colas se cortan si tiene mala calidad  

<img width="731" height="519" alt="image" src="https://github.com/user-attachments/assets/444d2724-efd0-4fc0-b0ec-0794c49316c2" />

<br>

---
<br>

# TEORÍA ENSAMBLAJES

Cómo vimos en clase, tener un genoma de referencia es clave para muchos de los análisis que queremos hacer para responder preguntas de investigación. Para ello, debemos realizar un ensamblaje. Hoy ensamblaremos el genoma de Escherichia coli y lo vamos a hacer de dos formas, usando secuencias de illumina y de Pacbio.

se usa un sbash para que cuando visualise una linea para facilitar la lectura en este caso todo correposnde a lia  isma linea de cpomando pero usando el simbolo facilita que indique al cluster que es una sola linea  

-Creo el genoma de referencia  
-Siempre mapeo contra mi genoma  
-Es importante saber cuantas veces se secuencia es deri la COBERTURA  

<br>

---
<br>
# Definiciones de:

## Reads:
## Contings:
## Scaffolds:

Cuando hacemos un ensamblaje la longitud maxima a la que se llega son scaffolds (fragmentos largos)

---

# TEORÍA DE GRAFOS

Teoria de grafos: Toman los reads y los divide en Kmers segun la cantidad de pares de bases , lo que hace es agregar de a 1 , siempre manteiendo un tamaño de 4 , el algoritmo arma rompecabezas : se maneja el concepto de la caja negra

<br>

---
<br>

# CALCULAR EL NÚMERO DE KMERS

Kmers: 4 mers = Fragmentos de 4 nucleotidos

<br>

---
<br>

# Código kmer.sh

```#!/bin/bash
#SBATCH -p normal #Particion (cola)
#SBATCH -N 1 # Numero de nodos
#SBATCH -n 2 # Numero de nucleos
#SBATCH -t 0-00:5 # limite de tiempo (D-HH:MM)
#SBATCH -o salida.out # Salida STDOUT
#SBATCH -e error.err # Salida STDERR
#SBATCH --mail-user=mariana.rozor@urosario.edu.co #Direccion e-mail a donde notificar el estado del trabajo
#SBATCH --mail-type=ALL #Especifica que eventos notificar al correo (ALL, BEGIN, END, REQUEUE, FAIL)```

```module load jellyfish
jellyfish count -C -m 21 -s 100M -t 4 \
ERR008613_1.fastq ERR008613_2.fastq \
-o before.jf
jellyfish histo before.jf > before.histo ```

<br>

---
<br>

# TRIMMOMATIC Y CORTE DE SINGLETOS

Los singletos son un error para el ensamblaje se debe quitar, se usa trimotaic usando la dependecia de java  
Se va quiytar calidades menor a 33:  
Solo quedaria:

<img width="814" height="147" alt="image" src="https://github.com/user-attachments/assets/5902f9aa-f67f-458c-bc06-c40b8a28d074" />

Se generan 2 archivos:

* paired: Cuando la forward y revers pasa el filtro de calidad  
* unpaired: Cuando solo una paso el filtro de calidad  

<br>

---
<br>

# INFORMACIÓN IMPORTANTE PARA TRIMMOMATIC

ES MUY IMPORTARTE ESTA INFROMACIÓN PARA QUE CORRA BIEN EL TRIMOMATIC:

información importante de estas secuencias:

Name: ECOLI-MC (multi-cell)  
Accession: ERR008613  
Organism: E. coli K-12 MG1655  
Type: Illumina paired-end  
Reads: 2×100 bp  
Insert size: ~215 bp  
Coverage: ~600×

<br>

---
<br>

# Código Trimmomatic

```#!/bin/bash
#SBATCH -p normal #Particion (cola)
#SBATCH -N 1 # Numero de nodos
#SBATCH -n 2 # Numero de nucleos
#SBATCH -t 0-00:5 # limite de tiempo (D-HH:MM)
#SBATCH -o salida.out # Salida STDOUT
#SBATCH -e error.err # Salida STDERR
#SBATCH --mail-user=mariana.rozor@urosario.edu.co #Direccion e-mail a donde notificar el estado del trabajo
#SBATCH --mail-type=ALL #Especifica que eventos notificar al correo (ALL, BEGIN, END, REQUEUE, FAIL)```

```Module load java11```

```java -jar /opt/ohpc/pub/apps/trimmomatic/0.38/bin/trimmomatic-0.38.jar PE \
-phred33 \
ERR008613_1.fastq ERR008613_2.fastq \
R1_paired.fastq R1_unpaired.fastq \
R2_paired.fastq R2_unpaired.fastq \
ILLUMINACLIP:/opt/ohpc/pub/apps/trimmomatic/0.38/bin/adapters/TruSeq3-PE.fa:2:30:10 \
LEADING:3 TRAILING:3 \
SLIDINGWINDOW:4:15 \
MINLEN:36```

<br>

---
<br>

# KMER DESPUÉS DEL CORTE

```#!/bin/bash
#SBATCH -p normal #Particion (cola)
#SBATCH -N 1 # Numero de nodos
#SBATCH -n 2 # Numero de nucleos
#SBATCH -t 0-00:5 # limite de tiempo (D-HH:MM)
#SBATCH -o salida.out # Salida STDOUT
#SBATCH -e error.err # Salida STDERR
#SBATCH --mail-user=mariana.rozor@urosario.edu.co #Direccion e-mail a donde notificar el estado del trabajo
#SBATCH --mail-type=ALL #Especifica que eventos notificar al correo (ALL, BEGIN, END, REQUEUE, FAIL)```

```module load jellyfish ```

```jellyfish count -C -m 21 -s 100M -t 4 \
R1_paired.fastq R2_paired.fastq \
-o after.jf
jellyfish histo before.jf > after.histo```

<br>

---
<br>

# CÓDIGO PARA ENSAMBLAJE

Importante usar el careful ya que  la idea es que se a cuidadoso que corte los singletos y bases de baja calidad es otra de termianr de limpiar

```#!/bin/bash
#SBATCH -p normal #Particion (cola)
#SBATCH -N 1 # Numero de nodos
#SBATCH -n 8 # Numero de nucleos
#SBATCH -t 0-00:50 # limite de tiempo (D-HH:MM)
#SBATCH -o salidaensamblaje.out # Salida STDOUT
#SBATCH -e errorensamblaje.err # Salida STDERR
#SBATCH --mail-user=mariana.rozor@urosario.edu.co #Direccion e-mail a donde notificar el estado del trabajo
#SBATCH --mail-type=ALL #Especifica que eventos notificar al correo (ALL, BEGIN, END, REQUEUE, FAIL)```

```module load spades```

```spades.py --careful -1 R1_paired.fastq -2 R2_paired.fastq -o ecoli_illumina```

<br>

---
<br>

# TAREA QUAST

Tarea de calcular las estadisticas del ensamblaje.... usar el codigo y analizar los resultados:  
Correr con salloc o con sbatch dependeindo si el cluster me da o no recursos  

`/datacnmat01/ciencias/appsbio/conda/pkgs/quast-5.2.0-py39pl5321h4e691d4_3/opt/quast-5.2.0/quast.py scaffolds.fasta -o quast_results`

<br>

---
<br>

# ANÁLISIS ESTADÍSTICOS DE QUAST

Se genera una carpeta de quast y datodos los reportes se puee visualizar en html o en formato .txt  
Se analiza:  
Se analizan valores de contings  por la longitud de lo contings tener contig n mayores a 50mil es muy bueno en illumina, numero de scaffolf  
GC% = 40 -50 % hasta 55 % es bueno  
Los valores que se reportan son: # contings lontitud promedio de cpntigs,  
N50: Al menos el 50 % de mi genoma tiene una longitud mayor a esa longitud de conting.  
Al menos la mitad de mis contings tiene una longitud de ese valor N50  
Dependiendo de los criterios que yo aplique puede generar cambios en el N50, puedo deir la longitud minima del los contings a emplear pero eso varia segun lo que yo quiera porque si hago lvalores alto puedo perder información.