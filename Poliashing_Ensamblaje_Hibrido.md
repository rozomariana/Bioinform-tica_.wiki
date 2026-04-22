# Pipeline de Polishing Genómico con Pilon

> Corrección de errores en ensamblajes usando lecturas Illumina paired-end

---

## 1. Indexación del Genoma

Prepara el genoma ensamblado para alineamiento rápido con BWA.

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:20
#SBATCH -o salida.out
#SBATCH -e error.err

module load bwa
bwa index assembly.fasta
```

| Parámetro | Descripción |
|-----------|-------------|
| `assembly.fasta` | Ensamblaje borrador (input) |

---

## 2. Mapeo de Lecturas Illumina

Alinea las lecturas paired-end contra el genoma de referencia.

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:20

module load bwa
bwa mem -t 8 assembly.fasta R1_paired.fastq R2_paired.fastq > aln.sam
```

| Parámetro | Descripción |
|-----------|-------------|
| `-t 8` | Número de núcleos (threads) |
| `R1_paired.fastq` | Lecturas forward |
| `R2_paired.fastq` | Lecturas reverse |
| `aln.sam` | Archivo de salida en formato SAM |

---

## 3. Procesamiento con Samtools

Convierte el SAM a BAM, lo ordena e indexa para uso con Pilon.

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:30

module load samtools
samtools view -S -b aln.sam > aln.bam       # SAM → BAM
samtools sort aln.bam -o aln_sorted.bam     # Ordenar por coordenadas
samtools index aln_sorted.bam               # Indexar
```

| Comando | Descripción |
|---------|-------------|
| `view -S -b` | Convierte SAM a BAM (binario) |
| `sort` | Ordena el BAM por coordenadas genómicas |
| `index` | Crea índice `.bai` requerido por Pilon |

---

## 4. Polishing con Pilon

Corrige errores de sustitución, inserciones y deleciones usando la cobertura Illumina.

```bash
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
```

| Parámetro | Descripción |
|-----------|-------------|
| `--genome` | Ensamblaje borrador (input) |
| `--frags` | BAM ordenado e indexado |
| `--output` | Nombre base del archivo de salida |
| `--outdir` | Carpeta donde se guardan los resultados |
| `--changes` | Genera lista de todas las correcciones aplicadas |
| `--vcf` | Exporta variantes detectadas en formato VCF |

---

## 5. Evaluación con QUAST

Evalúa la calidad del ensamblaje antes y después del polishing.

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:50

quast.py genoma_pilon.fasta -o quast_results
```

**Métricas clave que reporta QUAST:**

| Métrica | Qué indica |
|---------|------------|
| **N50** | Longitud mínima del contig que cubre el 50% del ensamblaje |
| **Nº de contigs** | Fragmentación del ensamblaje |
| **Errores por 100 kb** | Tasa de error residual |

---

## Interpretación y Estrategia de Iteraciones

```
Antes del polishing          Después del polishing
─────────────────────        ─────────────────────
↑ Errores por 100 kb    →    ↓ Errores por 100 kb  ✓
↓ Precisión             →    ↑ Precisión            ✓
N50 = X                 →    N50 ≈ X  (puede o no cambiar)
```

**Recomendación:** Correr Pilon **2–3 veces** de forma iterativa, usando el output de cada ronda como input de la siguiente. Detener cuando QUAST deje de mostrar mejoras entre iteraciones.

> ⚠️ **Nota importante:** El polishing mejora la **precisión de bases**, pero **no modifica la estructura** del ensamblaje (número de contigs, N50). Para mejorar la contiguidad se requieren otros enfoques (e.g., scaffolding con lecturas largas).









# Polishing Híbrido de Ensamblajes con Pilon

> Dos ensamblajes híbridos: uno con genoma ensamblado por **Flye** (PacBio) y otro con genoma ensamblado por **HiFi** (`ecoli.asm.fasta`), ambos corregidos con lecturas Illumina paired-end.

---

## Ensamblaje 1 — Genoma Flye + Illumina

### 1.1 Indexación del Genoma (Flye)

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:20
#SBATCH -o salida.out
#SBATCH -e error.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load bwa
bwa index assembly.fasta
```

---

### 1.2 Mapeo de Lecturas Illumina → Genoma Flye

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:20
#SBATCH -o salida.out
#SBATCH -e error.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load bwa
bwa mem -t 8 assembly.fasta R1_paired.fastq R2_paired.fastq > aln_illumina_flye.sam
```

---

### 1.3 Procesamiento con Samtools

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:30
#SBATCH -o salida.out
#SBATCH -e error.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load samtools
samtools view -S -b aln_illumina_flye.sam > aln_illumina.bam
samtools sort aln_illumina.bam -o aln_illumina_sorted.bam
samtools index aln_illumina_sorted.bam
```

---

### 1.4 Polishing con Pilon — Flye

Pilon identifica diferencias según el mapeo y, bajo el criterio de las secuencias Illumina, decide si conserva o corrige cada base del ensamblaje PacBio.

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:50
#SBATCH -o salidaPILON.out
#SBATCH -e errorPILON.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load java24/24.0.2
java -jar /home/bio.pt/data/pilon-1.24.jar \
  --genome assembly.fasta \
  --frags aln_illumina_sorted.bam \
  --output genoma_pilon_flye \
  --outdir result_pilon \
  --changes --vcf
```

---

### 1.5 Evaluación con QUAST — Flye

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:50
#SBATCH -o salidaPILON.out
#SBATCH -e errorPILON.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

/datacnmat01/ciencias/appsbio/conda/pkgs/quast-5.2.0-py39pl5321h4e691d4_3/opt/quast-5.2.0/quast.py \
  genoma_pilon_flye.fasta -o quast_results
```

---
---

## Ensamblaje 2 — Genoma HiFi (`ecoli.asm.fasta`) + Illumina

### 2.1 Indexación del Genoma (HiFi)

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:20
#SBATCH -o salida.out
#SBATCH -e error.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load bwa
bwa index ecoli.asm.fasta
```

---

### 2.2 Mapeo de Lecturas Illumina → Genoma HiFi

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:20
#SBATCH -o salida.out
#SBATCH -e error.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load bwa
bwa mem -t 8 ecoli.asm.fasta R1_paired.fastq R2_paired.fastq > aln_illumina_flye.sam
```

---

### 2.3 Procesamiento con Samtools

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:30
#SBATCH -o salida.out
#SBATCH -e error.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load samtools
samtools view -S -b aln_illumina_flye.sam > aln_illuminahifi.bam
samtools sort aln_illuminahifi.bam -o aln_illuminahifi_sorted.bam
samtools index aln_illuminahifi_sorted.bam
```

---

### 2.4 Polishing con Pilon — HiFi

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:50
#SBATCH -o salidaPILON.out
#SBATCH -e errorPILON.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load java24/24.0.2
java -jar /home/bio.pt/data/pilon-1.24.jar \
  --genome ecoli.asm.fasta \
  --frags aln_illuminahifi_sorted.bam \
  --output genoma_pilon_hifi \
  --outdir result_pilon \
  --changes --vcf
```

---

### 2.5 Evaluación con QUAST — HiFi

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:50
#SBATCH -o salidaPILON.out
#SBATCH -e errorPILON.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

/datacnmat01/ciencias/appsbio/conda/pkgs/quast-5.2.0-py39pl5321h4e691d4_3/opt/quast-5.2.0/quast.py \
  genoma_pilon_hifi.fasta -o quast_results
```

---

## Resumen de Archivos por Ensamblaje

| Paso | Flye | HiFi |
|------|------|------|
| Genoma input | `assembly.fasta` | `ecoli.asm.fasta` |
| SAM | `aln_illumina_flye.sam` | `aln_illumina_flye.sam` |
| BAM ordenado | `aln_illumina_sorted.bam` | `aln_illuminahifi_sorted.bam` |
| Output Pilon | `genoma_pilon_flye.fasta` | `genoma_pilon_hifi.fasta` |
| Carpeta QUAST | `quast_results/` | `quast_results/` |

