# 🧬 POLISHING DE GENOMA (PacBio + Illumina)
# ============================================================
# OBJETIVO:
# Corregir errores de un ensamblaje (PacBio/HiFi) usando lecturas Illumina.
#
# IDEA:
# - Ensamblaje = borrador
# - Illumina = corrector de alta precisión
#
# PROBLEMA:
# PacBio introduce errores (especialmente indels en homopolímeros).
# Illumina permite corregirlos mediante alineamiento y consenso.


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
# Prepara el genoma para que bwa pueda buscar coincidencias rápidamente.

# PARÁMETROS CLAVE:
# bwa index → crea índices del genoma
# assembly.fasta → ensamblaje (input)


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
# Alinea lecturas Illumina contra el ensamblaje para ubicar cada read en el genoma.

# PARÁMETROS CLAVE:
# -t 8 → número de núcleos
# assembly.fasta → referencia
# R1 / R2 → lecturas paired-end
# aln.sam → archivo de salida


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
# Convierte SAM (texto) → BAM (binario)

samtools sort aln.bam -o aln_sorted.bam
# Ordena por posición genómica

samtools index aln_sorted.bam
# Indexa el BAM para acceso rápido

# PARÁMETROS CLAVE:
# view → conversión de formato
# sort → ordenamiento
# index → indexación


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
# Pilon compara el ensamblaje con las lecturas Illumina alineadas.
# Si muchas lecturas indican una base distinta, corrige esa posición.

# PARÁMETROS CLAVE:
# --genome → ensamblaje original (borrador)
# --frags → BAM ordenado
# --output → nombre del archivo corregido
# --outdir → carpeta de salida
# --changes → lista de cambios realizados
# --vcf → variantes detectadas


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
# Evalúa la calidad del ensamblaje antes vs después del polishing.

# MÉTRICAS IMPORTANTES:
# N50 → continuidad del ensamblaje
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
# ↓ errores por 100 kb → mejora real
# ↑ precisión de bases
# N50 puede cambiar o no

# ITERACIONES:
# Recomendado ejecutar Pilon 2–3 veces
# - 1ª corrige errores grandes
# - 2ª refinamiento
# - 3ª mejoras marginales

# Detener cuando QUAST deje de mejorar

# IDEA FINAL:
# El polishing NO cambia la estructura del genoma,
# solo mejora la precisión base por base.