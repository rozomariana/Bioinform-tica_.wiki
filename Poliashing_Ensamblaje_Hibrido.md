# ============================================================
# 1. INDEXACIÓN DEL GENOMA
# ============================================================

#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:20
#SBATCH -o salida.out
#SBATCH -e error.err

module load bwa
bwa index assembly.fasta

# EXPLICACIÓN:
# Prepara el genoma para alineamiento rápido

# PARÁMETROS CLAVE:
# --genome: ensamblaje original


# ============================================================
# 2. MAPEO DE LECTURAS ILLUMINA
# ============================================================

#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:20

module load bwa
bwa mem -t 8 assembly.fasta R1_paired.fastq R2_paired.fastq > aln.sam

# EXPLICACIÓN:
# Alinea lecturas Illumina contra el genoma

# PARÁMETROS CLAVE:
# -t: número de núcleos
# R1/R2: lecturas paired-end
# salida: archivo .sam


# ============================================================
# 3. PROCESAMIENTO CON SAMTOOLS
# ============================================================

#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:30

module load samtools

samtools view -S -b aln.sam > aln.bam
samtools sort aln.bam -o aln_sorted.bam
samtools index aln_sorted.bam

# EXPLICACIÓN:
# Convierte, ordena e indexa el alineamiento

# PARÁMETROS CLAVE:
# view → SAM a BAM
# sort → ordena
# index → indexa


# ============================================================
# 4. POLISHING CON PILON
# ============================================================

#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:50

module load java24/24.0.2

java -jar pilon-1.24.jar \
  --genome assembly.fasta \
  --frags aln_sorted.bam \
  --output genoma_pilon \
  --outdir result_pilon \
  --changes --vcf

# EXPLICACIÓN:
# Corrige errores usando lecturas Illumina

# PARÁMETROS CLAVE:
# --genome: ensamblaje original (borrador)
# --frags: BAM ordenado
# --output: nombre del output
# --outdir: carpeta de salida
# --changes: lista de cambios
# --vcf: variantes


# ============================================================
# 5. EVALUACIÓN CON QUAST
# ============================================================

#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:50

quast.py genoma_pilon.fasta -o quast_results

# EXPLICACIÓN:
# Evalúa calidad del ensamblaje

# MÉTRICAS:
# N50
# número de contigs
# errores por 100 kb


# ============================================================
# INTERPRETACIÓN
# ============================================================

# ↓ errores → mejora
# ↑ precisión
# N50 puede cambiar o no

# ITERACIONES:
# correr Pilon 2–3 veces
# parar cuando QUAST no mejore

# IDEA FINAL:
# polishing mejora precisión, NO estructura