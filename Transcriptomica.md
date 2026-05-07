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


------------CLASE 2:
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
análisis downstream





#1.Descarga de genoma 
wget https://ftp.ensembl.org/pub/release-115/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz
wget https://ftp.ensembl.org/pub/release-115/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.chromosome.22.fa.gz
wget https://ftp.ensembl.org/pub/release-115/gtf/homo_sapiens/Homo_sapiens.GRCh38.115.gtf.gz

#2.Copie las secuencias...
cp difexpp_human /home/bio.pt/data/marianarozor/clases/transcriptomica/expreson_genoma_ref_anotation
#NO HICE FILTROSSSSS.... SERÁ QUE TOCABA O YA ESTABAN FILTRADOS??



#3. Codigo para todo el index_mapeo:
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

# Alineamientos
for line in $(cat nombres_archivos.txt)
do
$APP/hisat2 -p 8 -x chr22_genome_tran \
-1 $line.read1.fastq.gz \
-2 $line.read2.fastq.gz \
-S $line.sam \
2>> resumen_aln.txt
done

# SAM a BAM
for line in $(cat nombres_archivos.txt)
do
/datacnmat01/ciencias/appsbio/conda/envs/appsb/bin/samtools sort -@ 8 -o $line.bam $line.sam
rm $line.sam
done

rm -f tmp_*


#Para Analizar si todo salio bien:
ls
salloc
module load samtools
for i in *.bam
do
  echo "===== $i ====="
  samtools flagstat $i
done
less less resumen_aln.txt
#Anlaiszar loa nyerior sobre todo loq eusalio despeus del for o ademas ver si es lo msivo que esta en el archivo resumen_aln.txt

#4. Análisis de expresión (matrices y R studio)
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

el anterior es un head inverso estan quitando las ultimas 5 lineas....(no tienen comteos de genes) en la anterior tabla sale el gen y en las columnas la cantidad de vez que s eencontro por muestra.... entonces me idica cual es estan mas un tratamiento que en otro... pero se debe normalizar... para garntizar que no es porque se secuencio mas vez ... sino porque  de verdad esta sobre expresnadose 

# 8. CONCLUSIÓN SIMPLE
Error: falta índice .bai
Impacto: bajo (no rompe el análisis)
Solución: correr samtools index
Resultado: tu pipeline está bien
#ENTENDERRR ESTE ERROR PUES UGUAL FUNCIONO PERO EN  MI PROYECTO NO DEBE PASAR ESTO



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
#Se coloca cque con que estoy comaparando y las muestras a cual tratamiento pertenece.
my.contrasts <- makeContrasts(HBR_UHR=HBR-UHR, levels=design)
qlf <- glmLRT(fit, contrast=my.contrasts[,"HBR_UHR"])
summary(decideTests(qlf, p.value=0.05))

#IMPORTANTE EL ORDEN DE LA COMPARACIÓN EJMPLO SANO CONTRA CANCERIGENO IMPORTANTE SABER CULA ES LE TRATAMIENTO COMO PRIMER TRATMIENTO PORQUE LO QUE ME DA LA TABAL ES LO QUE SE DSOBRE EXPRESA  NO EN EL SANO SINO EN E SIGUEINTE OSEA EL ENFERMO... ENTOMVCES DEBO PENSSAR COMO COLOCO ESTO PARA SABER 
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


debo analisasr :
resumen_aln.txt o los resultados del for después del alineamiento usando los bam
y los 3 graficoss.odf que descarge
#Los archivos eesta  en este repositorio ya subidos para anlizarlos

<img width="526" height="176" alt="image" src="https://github.com/user-attachments/assets/cd4237ad-219e-4bba-b5c9-e57d58a34c9c" />


#Expliacion de la profe.

1. Si se corre sin gtf ose asin crera las pisiciones de splisin y de exones igual tiende a  salir bien
2. aln.txt me indica cuanto de mim  juestras ese alinuo o no contra el genoma de referencias.
3. cuando hacemos un mapeo es ideal mayor al 90 % porque menos se esta esta perdiedno infomacion
4. CONTEOS: Identifico la cantidad de genes que tengo, en cada tratamiento mas cantidad del gen indica que se esta sbre expresando 
que pasa en el casp de que no tengo bradizoitos 0 dpi... o seria los taquizoitos el control?? porque el programa no copara contra mi control para saber si relamente se esta sobre expresando o no? o si esun estado normal del parasito??'

1. ¿Quién es el control?Tu control es el 28 dpi (Estado Crónico Temprano).Vas a comparar al "viejo" contra el "joven":Control (Referencia): 28 dpi.Tratamiento: 120 dpi (Estado Crónico Tardío).2. ¿Qué te va a decir el programa?El programa va a buscar qué genes cambian en esos 92 días de diferencia. No estás comparando taquizoíto vs. bradizoíto, estás comparando Bradizoíto vs. Bradizoíto.Sobre-expresados (en 120 dpi): Son genes que el parásito necesita para la supervivencia a largo plazo, latencia profunda o para resistir al sistema inmune durante meses.Sub-expresados (en 120 dpi): Son genes que quizás eran importantes al principio de la cronicidad (día 28), pero que el parásito ya no necesita cuando el quiste está totalmente maduro y "dormido" en el día 120.


Se normaliza por muestra.
RPKM: normaliza po lecturas
fragmentos

trasncricopnes (kilobases)



ANALISIS:
<img width="650" height="589" alt="image" src="https://github.com/user-attachments/assets/1c639af6-425e-410d-bf7e-be609c6042fc" />
Se estima con un valor algoritmoco con p vlor menos a 0,005 tiene un color difernte y los que tiene un lod fold change masyo a 2 sob  que estan en ronojo pweor los que estan en la izquierda esta apagados y lso que estan a la derecha  lo que esta apa 
si comaparo sano vz sano lo que sale de la comparcion menos a fold change (subexpresados en el tramiento sano ) (overexpresion en sanos es los que etsan al lado derecho  )
hay que identificat cua,es son los genes del lado izq... pero para los sano......
si hubier acolocado enfermos contra sanos saldria diferntes y lo que indicaria que los que estan en laiz q son subexpresion en los enfermedos (
unp tiende a buscar losque mas se sobre espexron o los que mas se subexpresaron ( osea valores altos en el eje y)

<img width="630" height="541" alt="image" src="https://github.com/user-attachments/assets/39b35497-2c04-4933-8090-027115634c52" />

a nivel de esprexion de genes si hay diferncia entre un tratamientio y otro???
si se estah separando las lineas celulares sanas y on cancer...
que se predna uno u tro si esta relacionado con el cancer...
si no huviera seprarscio diriasmo que la causa de l cancer o es por expresion de genes sino a nivel de genoma...


<img width="579" height="552" alt="image" src="https://github.com/user-attachments/assets/4301eede-c1ff-45c0-a333-01cd7f34bfc6" />

Es un clasico hacer un heatmap...  se coloca enel eje  X el nombre de las muestras...  ada una correspoende a una columna y em el eje Y estan los nombres de genes esto s ehace a partir del valor de conteso, indicxa cuantas veces este gen  aparece mas o menis colocar amarillonaprece mucho  y rojo aparece menos veces, en la columan de enfermos los amarillos son los que mas se expresan.


MARIANAAAAAAAAAA MUEVALE PORQUE ESTO ES SOLO EXPRESION Y TU QUERIAS HACER DO (LO DE rutas y los de exponesssssssssss)