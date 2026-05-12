#Para identificar ADN de muestras ambientales... ( generalemnte es para identificar especies)
En humanos seria muestras fecales lo ams usado:
El ADN suele ser degradado porque son mjestras dificiles

-Metabarcoding: A base de un amplicon obtengo muchos gfragme tos de muetras especies (una parte de mi muestra y no todo)
-Shotgun: Fragmetos secuenciados aleatoriamente se tranata de identificar a aue partes corresponde ( de nuevo crena do un genoma compelto de cada una de las espedcis dentro de mi muestra) es posible reconstruir genomas completos individuales a partir del metagenoma, conocidos como MAGs (Metagenome-Assembled Genomes), los cuales pueden proporcionar gran cantidad de información sobre las especies estudiadas. ¿El problema? Se necesita mucho ADN y mucho dinero.



#Clase muestras de lugares de azufre y magnesio con baja cantidad de nutrientes (quienes sobreviven a estas codiciones extremas)
El estudio metagenómico específico con el que trabajaremos fue realizado para analizar la respuesta de la comunidad bacteriana de Cuatro Ciénegas al enriquecimiento de nutrientes. [En este trabajo](https://elifesciences.org/articles/49816#s4), los autores compararon las diferencias entre la comunidad microbiana en su ambiente natural oligotrófico y deficiente en fósforo y esa misma comunidad sometida a un tratamiento de fertilización.
<img width="1365" height="676" alt="image" src="https://github.com/user-attachments/assets/8c301d7d-1647-4204-9c8c-13adebaa7e05" />
Las forwrds tiene menor calidad
con trimomatic... Filtro:

#IMPORTARE QUE LO QUE SALGA ES  que terminen en fastq.gz
Module load java11
java -jar /opt/ohpc/pub/apps/trimmomatic/0.38/bin/trimmomatic-0.38.jar PE \
-phred33 \
JC1A_1.fastq JC1A_2.fastq \
R1_pairedJC1A.fastq.gz R1_unpaired.fastq.gz \
R2_pairedJC1A.fastq.gz R2_unpaired.fastq.gz \
ILLUMINACLIP:/opt/ohpc/pub/apps/trimmomatic/0.38/bin/adapters/TruSeq3-PE.fa:2:40:15 \
LEADING:3 TRAILING:3 \
SLIDINGWINDOW:4:20 \
MINLEN:35

java -jar /opt/ohpc/pub/apps/trimmomatic/0.38/bin/trimmomatic-0.38.jar PE \
-phred33 \
JP4D_1.fastq  JP4D_2.fastq  \
R1_pairedJP4D.fastq.gz R1_unpaired.fastq.gz \
R2_pairedJP4D.fastq.gz R2_unpaired.fastq.gz \
ILLUMINACLIP:/opt/ohpc/pub/apps/trimmomatic/0.38/bin/adapters/TruSeq3-PE.fa:2:40:15 \
LEADING:3 TRAILING:3 \
SLIDINGWINDOW:4:20 \
MINLEN:35



#ENSAMBLAR AHORA SI:
MetaSPAdes es un ensamblador de novo para datos NGS diseñado para ensamblar metagenomas grandes y complejos, y es uno de los programas más utilizados y recomendados. Hace parte del paquete SPAdes, el cual contiene diferentes pipelines de ensamblaje.

Algunos de los problemas que enfrenta el ensamblaje metagenómico son:

Diferencias en la cobertura entre genomas debido a las variaciones de abundancia en la muestra. El hecho de que distintas especies suelen compartir regiones conservadas. La presencia de múltiples cepas de una misma especie dentro de la comunidad.

SPAdes ya maneja el problema de cobertura no uniforme dentro de su algoritmo, por lo que resulta útil para ensamblar comunidades simples. Sin embargo, el algoritmo de metaSPAdes también aborda los otros problemas mencionados, permitiendo ensamblar metagenomas provenientes de comunidades complejas.

Carguemos el modulo de spades y corremos metaspades.py. Completen este script y hagan un ensamblaje por cada muestra, manden un sbatch on 8 nucleos y dos horas.

#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 5:00:00
#SBATCH -o salida_ensamblajemetagenomica.out
#SBATCH -e error_ensamblajemetagenomica.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL
module load spades
metaspades.py -1 R1_pairedJC1A.fastq.gz -2 R2_pairedJC1A.fastq.gz -o assembly_JC1A
metaspades.py -1 R1_pairedJP4D.fastq.gz -2 R2_pairedJP4D.fastq.gz -o assembly_JP4D



spades.py --careful -1 R1_paired.fastq -2 R2_paired.fastq -o ecoli_illumina
/datacnmat01/ciencias/appsbio/conda/pkgs/quast-5.2.0-py39pl5321h4e691d4_3/opt/quast-5.2.0/quast.py scaffolds.fasta -o quast_results

### Para Shoutg goundg se debe crear los mac  pero para metabarcoding no es obligatorio
Se crea una carpeta de donde esta el ensamblaje y ahi msimo coloco  los archivos R1_paired.fastq.gz  y R2_paired.fastq.gz

~/data/MaxBin-2.2.7/run_MaxBin.pl -thread 4 -contig contigs.fasta -reads R1_pairedJP4D.fastq.gz -reads2 R2_pairedJP4D.fastq.gz -out MAXBIN/JP4D
~/data/MaxBin-2.2.7/run_MaxBin.pl -thread 4 -contig contigs.fasta -reads R1_pairedJP4D.fastq.gz -reads2 R2_pairedJP4D.fastq.gz -out MAXBIN/JP4D


##TENGO QUE CORRER LO ANTERIOR Y LUEGO SI CORRO LO DE KRAKEN Y LUEGO SI VISULAIZAON COMO SIEMPRE EN PAVIAN 
EN PAVINA:
se puede visualizar  cuantas de las lecturas por grupos taxonómicos hay y cuadnto de toda la base se clasifico generalmente es mas difil con este tipo de meustra y sañen valores cercamos a 30 %
#salen Macs y la asignacuon taxonomica se hace para cada uno dde los mac n nuestro caso solo harenmoscon uno por el ejercicio que estamos haciendo


SE DESCARGA EL REPORT QUE ME SALGA Y EL DE LA DIRECCIÓN  LA RUTA ES E DATA REPORFILES 
