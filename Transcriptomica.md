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
