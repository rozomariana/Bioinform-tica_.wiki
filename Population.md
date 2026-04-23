ENTEDER LO QUE SE HACE ANTES PERO QUE NO HICIMSO EN CLASE ELLA HABL DE INDEXA Y MAPEAR PERO LUEGO QUE SE USARON OTOS PROGARMAS QPERI  JO ENTIENDO COMO TOCA ACTULZIAR ESOS APUTES PORQUE CUANDO DEBA HACERLO DEBO SABER QUE SE HACIA ANTES


1) 
(base) [bio.pt@caldas01 genoma_denovo]$ cat stack.sh

``#!/bin/bash
#SBATCH -p dev
#SBATCH -N 1
#SBATCH -n 4
#SBATCH -t 0-00:30
#SBATCH -o salida.out
#SBATCH -e error.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL``

``module load stacks
tsv2bam -P ./input_data -M map_population.txt -t 4``

2) 
(base) [bio.pt@caldas01 genoma_denovo]$ cat gstacks.sh

``#!/bin/bash
#SBATCH -p dev
#SBATCH -N 1
#SBATCH -n 4
#SBATCH -t 0-00:30
#SBATCH -o salida1.out
#SBATCH -e error1.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL``

``gstacks -P ./input_data/ -M map_population.txt -t 4``


3)


# Análisis de poblaciones
Ahora hagamos un cálculo de estadísticas poblacionales con el script populations, el programa calcula las estadísticas de genética de la población, como es la heterocigosidad esperada y observada, π y FIS en cada posición y general. Populations también compara todas las poblaciones por pares para calcular FST. Además, populations tiene muchas opciones de filtrado para incluir solo loci o sitios variantes que ocurren en ciertas frecuencias en cada población o en la metapoblación.

Creen un folder donde guardar los resultados de este análisis.

Ya saben escribir scripts, creen el script para calcular dichas estadísticas:

El comando es populations

mkdir result
populations -P input_data -O result -M map_population.txt -t 4 -p 2 -r 0.8 --min-mac 2 --max-obs-het 0.5 --write-random-snp --fstats --vcf




Parámetros:

-P,--in_path = directorio de entrada que tenga los archivos generados por Stacks (input_data).

-O,--out_path = ruta a un directorio donde escribir los archivos de salida (predeterminado al valor de -P).

-M,--popmap = ruta a un mapa de población (lo mismo que se usó antes).

-t,--threads = habilitar la ejecución paralela con número de subprocesos (predeterminado 1, usaremos 2).

-p,--min-populations [int] = número mínimo de poblaciones en las que debe estar presente un locus para ser procesado (usaremos 2).

-r,--min-samples-per-pop [float] = porcentaje mínimo de individuos en una población requerido para procesar un locus para esa población (usaremos 0.8).

-R,--min-samples-overall [float] = porcentaje mínimo de individuos en poblaciones requerido para procesar un locus (usaremos 0.8).

--min-mac [int] = especificar el número mínimo de muestras que un alelo tiene que estar presente para procesar un SNP (aplicado a la metapoblación, usaremos 2).

--max-obs-het [float] = especificar la heterocigosidad máxima observada requerida para procesar un sitio de nucleótidos en un locus (aplicado a la metapoblación, usaremos 0.5).

--write-random-snp = restringir el análisis de datos a un SNP aleatorio por locus.

--fstats = habilitar estadísticas basadas en SNPs y las F basadas en haplotipos.

--vcf = output SNPs y haplotipos en Variant Call Format (VCF).


IMPORTANTE REVISAR EÑ SUMARI LOS VALORES DE FYS T LOS HAPLOTIPOS Y EL SUMSTASTS
<img width="842" height="118" alt="image" src="https://github.com/user-attachments/assets/87fb31a3-1084-4f8a-9df2-ecd58d54e3f9" />


<img width="591" height="250" alt="image" src="https://github.com/user-attachments/assets/5ce2204c-112f-4417-9e45-76742d2d24fe" />
Análisis: 