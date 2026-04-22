# 🧬 POLISHING DE GENOMAS (PacBio + Illumina)
# ============================================================
# OBJETIVO:
# Corregir errores del ensamblaje generado con lecturas largas (PacBio/HiFi)
# usando lecturas cortas de alta precisión (Illumina).
#
# IDEA CLAVE:
# El ensamblaje = borrador
# Illumina = corrector ortográfico
#
# PROBLEMA:
# PacBio introduce errores (especialmente indels en homopolímeros)
# Illumina permite corregirlos mediante consenso


# ============================================================
# FLUJO GENERAL
# 1. Indexación del genoma
# 2. Mapeo de lecturas Illumina
# 3. Procesamiento del alineamiento (SAM → BAM → SORT → INDEX)
# 4. Polishing con Pilon
# 5. Evaluación con QUAST
# ============================================================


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
# Este paso prepara el genoma para que bwa pueda buscar rápidamente coincidencias.
# Sin indexación, el alineamiento sería extremadamente lento.

# PARÁMETROS CLAVE:
# bwa index → crea archivos auxiliares (.bwt, .pac, etc.)
# assembly.fasta → genoma ensamblado (input principal)


# ============================================================
# 2. MAPEO DE LECTURAS ILLUMINA
# ============================================================
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:20
#SBATCH -o salida.out
#SBATCH -e error.err

module load bwa
bwa mem -t 8 assembly.fasta R1_paired.fastq R2_paired.fastq > aln.sam

# EXPLICACIÓN:
# Alinea las lecturas Illumina contra el ensamblaje.
# Esto permite saber qué base de Illumina corresponde a qué posición del genoma.

# PARÁMETROS CLAVE:
# -t 8 → número de núcleos (acelera el proceso)
# assembly.fasta → referencia (genoma a corregir)
# R1 / R2 → lecturas paired-end
# aln.sam → archivo de salida (texto grande, no eficiente)


# ============================================================
# 3. PROCESAMIENTO CON SAMTOOLS
# ============================================================
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:30
#SBATCH -o salida.out
#SBATCH -e error.err

module load samtools

samtools view -S -b aln.sam > aln.bam
# Convierte SAM (texto) → BAM (binario, más eficiente)

samtools sort aln.bam -o aln_sorted.bam
# Ordena el BAM por posición genómica (requisito para análisis posteriores)

samtools index aln_sorted.bam
# Crea índice para acceso rápido por coordenadas

# PARÁMETROS CLAVE:
# view → conversión de formato
# sort → organización del archivo
# index → acceso eficiente


# ============================================================
# 4. POLISHING CON PILON
# ============================================================
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:50
#SBATCH -o pilon.out
#SBATCH -e pilon.err

module load java24/24.0.2

java -jar pilon-1.24.jar \
  --genome assembly.fasta \
  --frags aln_sorted.bam \
  --output genoma_pilon \
  --outdir result_pilon \
  --changes --vcf

# EXPLICACIÓN:
# Pilon compara el ensamblaje con las lecturas alineadas.
# Si muchas lecturas Illumina indican una base diferente,
# Pilon corrige esa posición en el genoma.

# PARÁMETROS CLAVE:
# --genome → ensamblaje original (borrador)
# --frags → BAM ordenado con lecturas alineadas
# --output → nombre del genoma corregido
# --outdir → carpeta de resultados
# --changes → lista detallada de cambios realizados
# --vcf → variantes detectadas (SNPs, indels)


# ============================================================
# 5. EVALUACIÓN CON QUAST
# ============================================================
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:50
#SBATCH -o quast.out
#SBATCH -e quast.err

quast.py genoma_pilon.fasta -o quast_results

# EXPLICACIÓN:
# Permite comparar calidad antes vs después del polishing.

# MÉTRICAS IMPORTANTES:
# N50 → tamaño de contigs (continuidad)
# número de contigs → fragmentación
# errores por 100 kb → precisión


# ============================================================
# 6. PIPELINE HÍBRIDO (HiFi + Illumina)
# ============================================================

# Indexación
bwa index ecoli.asm.fasta

# Mapeo
bwa mem -t 8 ecoli.asm.fasta R1_paired.fastq R2_paired.fastq > aln_hifi.sam

# Procesamiento
samtools view -S -b aln_hifi.sam > aln_hifi.bam
samtools sort aln_hifi.bam -o aln_hifi_sorted.bam
samtools index aln_hifi_sorted.bam

# Pilon
java -jar pilon-1.24.jar \
  --genome ecoli.asm.fasta \
  --frags aln_hifi_sorted.bam \
  --output genoma_pilon_hifi \
  --outdir result_pilon \
  --changes --vcf

# QUAST
quast.py genoma_pilon_hifi.fasta -o quast_results


# ============================================================
# INTERPRETACIÓN FINAL
# ============================================================

# RESULTADOS ESPERADOS:
# ↓ errores por 100 kb → mejora real del ensamblaje
# ↑ precisión de bases
# N50 puede cambiar o mantenerse igual (depende del tipo de corrección)

# ITERACIONES:
# Se recomienda ejecutar Pilon 2–3 veces:
# - Primera ronda → corrige errores grandes
# - Segunda → refinamiento
# - Tercera → mejoras marginales

# Detener cuando QUAST deje de mostrar mejoras claras

# IDEA FINAL:
# El polishing NO cambia la estructura global del genoma
# → solo mejora la precisión base por base