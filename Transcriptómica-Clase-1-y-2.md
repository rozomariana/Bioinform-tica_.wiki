# Pipeline de Análisis Transcriptómico

A continuación se detallan los pasos para el análisis de lecturas de RNA-seq, desde el control de calidad inicial hasta el ensamblaje de novo.

## 1. Control de Calidad Inicial (FastQC)
Para analizar la calidad de las lecturas crudas:

```bash
module load fastqc
(base) [bio.pt@caldas01 rnaseq_reads]$ fastqc *.fastq
```

### Descarga de resultados a local:
```bash
scp -i bio.pt.pem -P 53841 bio.pt@loginpub-hpc.urosario.edu.co:/home/bio.pt/data/marianarozor/clases/transcriptomica/rnaseq_reads/*fastqc.html /mnt/c/Users/Mariana\ Rozo/Downloads/
```

---

## 2. Corrección de Lecturas (Rcorrector)
Se ejecuta `run_rcorrector.pl` para cada tratamiento utilizando un bucle `for` basado en un archivo de texto con los prefijos.

### Configuración del Job (SLURM):
```bash
#!/bin/bash
#SBATCH -p normal 
#SBATCH -N 1
#SBATCH -n 4
#SBATCH -t 00:20 
#SBATCH -o salida_corrector.out 
#SBATCH -e error_corrector.err 
#SBATCH --mail-user=paula.torres@urosario.edu.co 
#SBATCH --mail-type=ALL

module load perl
for line in $(cat nombres_archivos.txt)
do
  perl /opt/ohpc/pub/apps/rcorrector/run_rcorrector.pl -t 8 -1 $line.left.fq.gz -2 $line.right.fq.gz
done
```

**Archivo `nombres_archivos.txt`:**
*   Sp_ds
*   Sp_hs
*   Sp_log
*   Sp_plat

---

## 3. Filtrado de Lecturas (FilterUncorrectable)
Eliminación de lecturas con nucleótidos ambiguos (N) o errores de K-mer imposibles de corregir.

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -o salida_corrector.out

module load python/2.7.10
for line in $(cat nombres_archivos.txt)
do
  python2 /opt/ohpc/pub/apps/TranscriptomeAssemblyTools/FilterUncorrectabledPEfastq.py \
  $line.left.cor.fq.gz -2 $line.right.cor.fq.gz
done
```

---

## 4. Remoción de Adaptadores (Trim Galore)
Limpieza de adaptadores y filtrado por calidad (Q5) y longitud mínima (36 bp).

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -o salida_corrector.out

module load python
for line in $(cat nombres_archivos.txt)
do
  /home/bio.pt/data/TrimGalore-0.6.0/trim_galore \
  --path_to_cutadapt /datacnmat01/biologia/usuarios/bio.pt/.conda/envs/Trim-galore/bin/cutadapt \
  --paired --phred33 --output_dir trimmed_reads --length 36 -q 5 \
  --stringency 1 -e 0.1 unfixrm_$line.left.cor.fq unfixrm_$line.right.cor.fq
done
```

---

## 5. Ensamblaje de Novo (Trinity)
Ensamblaje de los transcritos utilizando todas las lecturas filtradas y corregidas.

### Configuración del Job:
```bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 10
#SBATCH -t 00-00:30:30
#SBATCH --mem=10G
#SBATCH -o ensamblaje.out
#SBATCH --mail-user=mariana.rozor@urosario.edu.co

module load java11/11.0.13
module load perl/5.32.0
module load salmon
module load samtools
module load jellyfish
module load bowtie2/2.4.4
 
/datacnmat01/biologia/biologia.evolutiva/fabianc.salgado/POCtrinity/opt/trinity-2.9.1/Trinity \
--seqType fq --SS_lib_type RF --max_memory 10G --CPU 10 \
--left *.cor_val_1.fq --right *.cor_val_2.fq --output ./trinity_out
```

---

## 6. Evaluación de Calidad del Ensamblaje
Cálculo de estadísticas básicas (N50, número de contigs) del archivo `Trinity.fasta`.

```bash
/datacnmat01/biologia/biologia.evolutiva/fabianc.salgado/POCtrinity/bin/TrinityStats.pl Trinity.fasta >> calidad.txt
```

**Ruta de trabajo final:**
`cd /home/bio.pt/data/marianarozor/clases/transcriptomica/rnaseq_reads/trimmed_reads/trinity_out`


# CLASE 2 TRANSCRIPTOMICA ANALISIS DE EXPRESIÓN DE GENES

```
GTF
 ↓
extraer splice sites y exones
 ↓
crear índice HISAT2
 ↓
mapear reads RNA-seq
 ↓
obtener SAM
 ↓
convertir a BAM ordenado
 ↓
análisis
```

### Descarga de genoma 

```
wget https://ftp.ensembl.org/pub/release-115/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz
wget https://ftp.ensembl.org/pub/release-115/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.chromosome.22.fa.gz
wget https://ftp.ensembl.org/pub/release-115/gtf/homo_sapiens/Homo_sapiens.GRCh38.115.gtf.gz
```

###  Copie las secuencias...

```
cp difexpp_human /home/bio.pt/data/marianarozor/clases/transcriptomica/expreson_genoma_ref_anotation
#NO HICE FILTROSSSSS.... SERÁ QUE TOCABA O YA ESTABAN FILTRADOS??
```

###  Codigo para todo el index_mapeo:

```
nano index_mapeo.sh

#!/bin/bash
#SBATCH -p dev
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 10:00:00
#SBATCH -o salida_mapeo_humano_22.out
#SBATCH -e error_mapeo_humano_22.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

#Ruta de donde estan los scribs de HISAT2
APP=/datacnmat01/ciencias/appsbio/conda/envs/appsb/bin

# Creacion de archivos de sites
$APP/hisat2_extract_splice_sites.py chr22_with_ERCC92.gtf > splicesites.tsv

# Creacion de archivos de exones
$APP/hisat2_extract_exons.py chr22_with_ERCC92.gtf > exons.tsv

# Creación del index
$APP/hisat2-build -p 8 --ss splicesites.tsv --exon exons.tsv chr22_with_ERCC92.fa chr22_genome_tran

# Nombres de muestras
ls *fastq.gz | sed 's/\.read.*//' > nombres_archivos.txt

```

### Alineamientos

```
for line in $(cat nombres_archivos.txt)
do
$APP/hisat2 -p 8 -x chr22_genome_tran \
-1 $line.read1.fastq.gz \
-2 $line.read2.fastq.gz \
-S $line.sam \
2>> resumen_aln.txt
done
```


### SAM a BAM


```
for line in $(cat nombres_archivos.txt)
do
/datacnmat01/ciencias/appsbio/conda/envs/appsb/bin/samtools sort -@ 8 -o $line.bam $line.sam
rm $line.sam
done

rm -f tmp_*
```


### Para Analizar si todo salio bien:

```
ls
salloc
module load samtools
for i in *.bam
do
  echo "===== $i ====="
  samtools flagstat $i
done

less less resumen_aln.txt
```


#Analizar lo anterior sobre todo lo  que salio despues del for o ademas ver si es lo mismo que esta en el archivo resumen_aln.txt
#4. Análisis de expresión (matrices y R studio)


```
nano conteos.sh

#!/bin/bash
#SBATCH -p dev
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 10:00:00
#SBATCH -o salida_conteo_matrix.out
#SBATCH -e error_conteo_matrix.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

APP=/datacnmat01/ciencias/appsbio/conda/envs/appsb/bin
for line in $(cat nombres_archivos.txt)
do
$APP/htseq-count \
  --format=bam \
  --order=pos \
  --mode=intersection-strict \
  --stranded=reverse \
  --minaqual=1 \
  --type=exon \
  --idattr=gene_id \
  $line.bam \
  chr22_with_ERCC92.gtf > ${line}_gene.tsv
done

join UHR_Rep1_gene.tsv UHR_Rep2_gene.tsv | join - UHR_Rep3_gene.tsv | join - HBR_Rep1_gene.tsv | join - HBR_Rep2_gene.tsv | join - HBR_Rep3_gene.tsv > gene_read_counts_table_all.tsv
echo "GeneID UHR_Rep1 UHR_Rep2 UHR_Rep3 HBR_Rep1 HBR_Rep2 HBR_Rep3" > header.txt
cat header.txt gene_read_counts_table_all.tsv > head_gene_read_counts_table_all.tsv
head -n -5 head_gene_read_counts_table_all.tsv > final_gene_read_counts_table_all.tsv
```

#**Expliccación:** El anterior es un head inverso estan quitando las ultimas 5 lineas....(no tienen conteos de genes) en la anterior tabla sale el gen y en las columnas la cantidad de veces que se encontro por muestra.... entonces me indica cual es estan mas en un tratamiento sobre el otro tratamiento... pero se debe normalizar... para garantizar que no es porque se secuencio mas vez ... sino porque  de verdad esta sobre expresandose.

Me salio un error:
* Error: falta índice .bai
* Impacto: bajo (no rompe el análisis)
* Solución: correr samtools index
* Resultado: tu pipeline está bien
Igual funciono el codigo pero debo comprender porque ocurrio para prevenir.


```
module load R 3.6.3
R
library(edgeR)

library(ggrepel)

library(gplots)

library(RColorBrewer)

library(dplyr)

library(viridis)

x <- read.table("final_gene_read_counts_table_all.tsv", header=TRUE)

row.names(x) <- x$GeneID

x1 <- subset(x, select=-GeneID)

#Seleciona la columna genId que vhabia usado para que quedaran los genes por fila... por eso con select lo quito

x1[] <- lapply(x1, as.numeric)

x <- as.matrix(x1)

group <- factor(c("UHR","UHR","UHR","HBR","HBR","HBR"))

y <- DGEList(counts=x, group=group)

levels(y$samples$group)

design <- model.matrix(~0+group, data=y$samples)

colnames(design) <- levels(y$samples$group)

y <- calcNormFactors(y)

y <- estimateDisp(y, design)

fit <- glmFit(y, design)
```

#Se coloca que con que estoy comparando y las muestras a cual tratamiento pertenece.
my.contrasts <- makeContrasts(HBR_UHR=HBR-UHR, levels=design)



```
qlf <- glmLRT(fit, contrast=my.contrasts[,"HBR_UHR"])
summary(decideTests(qlf, p.value=0.05))
```

Expliacción tabla anterior: FOTO BUSCAR ...

Se reconoce los genes en la primera columna resaltandos elos ARCC que son los controles artificiles,  los valores estadisticos LogFC: Indiica cuanto cambia de la muestra A a la muestra B (cuantas veces cambia de una sobre otra) siendo los valores negativos genes subexpresados y genes positivos estan sobre expresados (alli se aplica el segundo filtro teniendo en cuenta un LogFC>2 o <2; y el p-valor: Indica si lso resulatdos son a al azar, el FDR es un valor de p-valor corregido. y se analiza el LR  usa el principo de chi-curdado con gardos de libertad en este caso s eevaluza eque entre mas grande mejor.

### **IMPORTANTE:** Orden de ComparaciónAl analizar la tabla, el orden debe ser Sano vs. Cancerígeno (Control vs. Tratamiento). La expresión génica mostrada corresponde a lo que se sobreexpresa en la muestra enferma/tratada respecto a la sana, no al revés. Es fundamental definir cuál es el primer tratamiento para interpretar correctamente la sobreexpresión.

```
topTags(qlf)
points <- 23
colors <- c("red","blue")

pdf("plotMDS_2.pdf")

plotMDS(y, col=colors[group], pch=15)

legend("top", legend=levels(group), pch=15, col=colors)

dev.off()

resLRTfilt <- topTags(qlf, n=nrow(y$counts))

volcanoData <- cbind(resLRTfilt$table$logFC, -log10(resLRTfilt$table$FDR))

colnames(volcanoData) <- c("logFC","negLogPval")

DEGs <- resLRTfilt$table$FDR < 0.05 & abs(resLRTfilt$table$logFC) > 1

point.col <- ifelse(DEGs, "red", "black")

pdf("volcano.pdf")

plot(volcanoData, pch=16, col=point.col, cex=0.5)

dev.off()

logcounts <- cpm(y, log=TRUE)

var_genes <- apply(logcounts, 1, var)

select_var <- names(sort(var_genes, decreasing=TRUE))[1:100]

highly_variable_lcpm <- logcounts[select_var,]

dim(highly_variable_lcpm)

mypalette <- scale_fill_viridis(discrete=TRUE)

pdf("heatmap.pdf")

heatmap.2(highly_variable_lcpm, trace="none", main="Top 500 most variable genes across samples", key=TRUE)

dev.off()

scp -i bio.pt.pem -P 53841 bio.pt@loginpub-hpc.urosario.edu.co:/home/bio.pt/data/marianarozor/clases/transcriptomica/expreson_genoma_ref_anotation/difexpp_human/*.pdf /mnt/c/Users/Mariana\ Rozo/Downloads/
```



#  **Expliacion de la profe.**

### Guía de Procesamiento y Análisis de Datos de Secuenciación (RNA-Seq)

#### 1. Mapeo y Archivos de Anotación (GTF)
El proceso de alineamiento puede realizarse sin un archivo de referencia de sitios de splicing (GTF); el software intentará identificar las posiciones de los exones de forma *de novo*. Sin embargo, aunque suele "salir bien", el uso de un GTF mejora significativamente la precisión al mapear lecturas en uniones de exones conocidas.

#### 2. Control de Calidad del Alineamiento (`aln.txt`)
El archivo de reporte de alineamiento es crucial para determinar el éxito del experimento. Indica qué porcentaje de nuestras muestras logró alinearse correctamente contra el genoma de referencia. Un reporte bajo sugiere contaminación, degradación del ARN o una mala elección del genoma de referencia.

#### 3. Umbrales de Calidad en el Mapeo
En un experimento de alta calidad, se busca un porcentaje de mapeo **superior al 90%**. Si el valor es considerablemente menor, existe una pérdida crítica de información, lo que puede sesgar los resultados finales y reducir la potencia estadística para detectar genes diferencialmente expresados.

#### 4. Cuantificación y Conteo de Genes
El conteo identifica la abundancia de transcritos en cada tratamiento. En términos generales, una mayor cantidad de lecturas (counts) asignadas a un gen específico indica que este se está **sobreexpresando** en esa condición particular.

#### 5. Definición del Grupo Control (Caso Toxoplasma)
Para determinar si hay sobreexpresión, el programa siempre necesita un punto de comparación. 
*   **El Control:** En tu caso, si buscas ver el cambio hacia el estado de bradizoíto, los **taquizoítos (0 dpi)** actúan como el control (estado basal/normal).
*   **La Lógica para mi proyecto:** El programa no "sabe" qué es normal por sí solo; debo indicarle que compare el tratamiento (ej. 120 DPI / bradizoítos) contra el control (0 dpi) o en mi caso seria (28 DPI). Solo así sabrás si la expresión es un cambio inducido o el estado normal del parásito.

#### 6. Normalización de los Datos
Para que las muestras sean comparables entre sí, es obligatorio normalizar los conteos brutos, eliminando sesgos por profundidad de secuenciación y tamaño del gen:

*   **RPKM (Reads Per Kilobase Million):** Normaliza el conteo de lecturas considerando tanto el tamaño total de la biblioteca (lecturas totales) como la longitud del gen (kilobases).
*   **FPKM (Fragments Per Kilobase Million):** Similar al RPKM, pero utilizado en secuenciación *Paired-end*, donde se cuentan fragmentos en lugar de lecturas individuales.
*   **TPM (Transcripts Per Million):** Actualmente es el estándar más aceptado, ya que facilita la comparación directa de la proporción de genes entre diferentes muestras.


# _**TALLER ANÁLISIS DE EXPRESIÓN DIFERENCIAL DE GENES.**_

## **Calidad del alineamiento:**


**Head**

<img width="711" height="664" alt="image" src="https://github.com/user-attachments/assets/2bc30e55-2c54-4370-b2ce-5fb3f0be079a" />


**Tail**

<img width="724" height="645" alt="image" src="https://github.com/user-attachments/assets/d13dda7c-ffae-4346-8d03-6a9d9e568fbe" />


**Explicación:** Se evaluó la calidad del alineamiento de las lecturas contra el genoma de referencia humano, resumidos en el archivo _resumen_aln.txt._ En todos los casos se obtuvieron tasas de alineamiento global superiores al **99.94%,** lo que representa una calidad de secuenciación y preprocesamiento óptima. Ademas se reconoce que, más del 97% de los pares de lecturas alineó de manera correcta y única al genoma de referencia, mapeando a una sola región genómica. El porcentaje de lecturas  que no se alinearon fue inferior al 2% en todos los casos, y la fracción de lecturas que no logró alinear fue mínima (<0.06%), lo que indica que prácticamente la totalidad de las lecturas generadas se ubicaron en el genoma de referencia, estos datos  nos indican una mayor confianza para el análisis de conteos y expresión diferencial.


## **Grafico 1. Gráfico de volcán**

<img width="650" height="589" alt="image" src="https://github.com/user-attachments/assets/1c639af6-425e-410d-bf7e-be609c6042fc" />


El anterior gráfico integra simultáneamente la magnitud del cambio en expresión (log₂ Fold Change, logFC en el eje X) y la significancia estadística (–log₁₀ del p-valor en el eje Y). En este gráfico, cada punto representa un gen: aquellos coloreados en rojo cumplen simultáneamente con un p-valor ajustado < 0.005 y un logFC > 2, siendo por tanto los genes con cambios de expresión biológicamente relevantes y estadísticamente robustos. Los genes ubicados en el lado izquierdo del gráfico (logFC negativo) corresponden a genes subexpresados en la condición de referencia (Control) respecto a la condición comparada (Enfermos en este caso), mientras que los genes del lado derecho (logFC positivo) corresponden a genes sobreexpresados. Los genes de mayor interésson aquellos que, además de superar los umbrales de significancia y magnitud, presentan los valores más altos en el eje Y, ya que combinan un cambio de expresión grande con una probabilidad de error mínima. Los puntos negros representan genes que, si bien pueden tener algún grado de cambio en expresión, no alcanzan los umbrales establecidos y por tanto no se consideran diferencialmente expresados.


### **Anotación explicada por la profe:** Si hubiera colocado enfermos contra sanos saldria diferente el gráfico y lo que indicarí que los que estan en la parte izquierda de la gráfica son subexpresados en los enfermos 


## **Grafico 2 PCA**

Pregunta guía: ¿A nivel de exprecion de genes si hay diferencia entre un tratámiento y otro?


<img width="630" height="541" alt="image" src="https://github.com/user-attachments/assets/39b35497-2c04-4933-8090-027115634c52" />


En este análisis, cada punto representa una muestra y la distancia entre puntos refleja su disimilitud en términos de perfil de expresión génica: muestras con perfiles similares aparecen agrupadas (en este caso se agrupa mas las muestras de cancer), mientras que muestras con perfiles distintos aparecen alejadas (muestras control). El gráfico revela una separación clara y consistente entre las dos condiciones analizadas — HBR ( color rojo) y UHR  (Color azul) — a lo largo de la primera dimensión (eje X), que típicamente captura la mayor fuente de variabilidad en los datos. Esta separación indica que las diferencias en expresión génica  de forma global entre ambas condiciones son bastantes diferentes y que realmente que esten existiendo sobreexpresiones y subexpresiones de genes  si esta relacionado con la presencia de cancer en las celuals analizadas. Si las muestras de ambas condiciones no mostraran separación en este gráfico, ello indicaría que las diferencias observadas a nivel transcriptómico son insuficientes para distinguir los grupos, si no existieran las anteriores diferencias entre condiciones se pensaría que no tendría un origen en la regulación de la expresión génica  el cancer sino que estaría ejerciendo efecto otros niveles de regulación como modificaciones genómicas o postraduccionales.


## **Grafico 3. Heatmap** 


<img width="579" height="552" alt="image" src="https://github.com/user-attachments/assets/4301eede-c1ff-45c0-a333-01cd7f34bfc6" />


Finalmente, se construyó un mapa de calor a partir de los 500 genes con mayor variabilidad de expresión entre todas las muestras, seleccionados con base en la varianza de sus valores de conteo normalizados. En este gráfico, el eje X corresponde a las muestras y el eje Y corresponde a los genes, donde la intensidad del color de cada celda representa el nivel de expresión del gen en esa muestra: el color amarillo indica alta expresión relativa y el color rojo indica baja expresión. El dendrograma jerárquico generado tanto en filas como en columnas agrupa automáticamente los genes y las muestras según la similitud de sus perfiles de expresión. Se puede observar que las muestras de cada condición agrupan entre sí de forma coherente a lo que es esperado, y que existe un conjunto de genes claramente sobreexpresados en una condición que se encuentran simultáneamente subexpresados en la otra (diferenciando la condición control y con cancer), formando bloques de color contrastante indicador de un perfil de expresión diferencial para cada grupo. 


### **Anotación explicada por la profe**: Este tipo de representación es ampliamente utilizado en publicaciones científicas como herramienta exploratoria para visualizar patrones globales de expresión y confirmar que el agrupamiento de las muestras es coherente con el diseño experimental antes de proceder a interpretaciones biológicas más específicas.

