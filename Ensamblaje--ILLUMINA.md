# 🧬 PIPELINE COMPLETO ILLUMINA: Genoma de *E. coli*

**DESCARGA · QC · ENSAMBLAJE · ANÁLISIS**

<br>

---

# 1. Descargar

```
module load sratoolkit/3.2.0
prefetch ERR008613
```

<br>

---

# 2. Transformar el .sra a fastq

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 2
#SBATCH -t 0-00:5
#SBATCH -o salida.out
#SBATCH -e error.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load sratoolkit/3.2.0

fasterq-dump ERR008613/ERR008613.sra --split-files
```

<br>

---

# 3. Obtener archivos .fastqc.zip

```
module load fastqc
fastqc *name.fastq
```

---

# 4. Descargar y revisar calidad

```bash
scp -i bio.pt.pem -P 53841 bio.pt@loginpub-hpc.urosario.edu.co:/home/bio.pt/data/marianarozor/clases/ensamblaje/illumina/ERR008613_1_fastqc.zip /mnt/c/Users/Mariana\ Rozo/Downloads/

scp -i bio.pt.pem -P 53841 bio.pt@loginpub-hpc.urosario.edu.co:/home/bio.pt/data/marianarozor/clases/ensamblaje/illumina/ERR008613_2_fastqc.zip /mnt/c/Users/Mariana\ Rozo/Downloads/
```

---

# 5. Visualización

- Los archivos HTML deben descargarse junto con sus carpetas asociadas.  
- Se pueden modificar (HTML/Java).  
- Las lecturas de baja calidad suelen cortarse en los extremos.

---

# 🧠 TEORÍA DE ENSAMBLAJES

Para responder preguntas biológicas, necesitamos un **genoma de referencia**, que se obtiene mediante ensamblaje.

- Se ensamblará *E. coli* usando:
  - Illumina
  - PacBio

### Conceptos clave

- Se usa `\` para indicar continuidad de una misma línea en bash  
- Siempre se mapea contra un genoma de referencia  
- Importante: **Cobertura (coverage)**  

---

# 📚 Definiciones

## Reads  
Fragmentos cortos de secuencias

## Contigs  
Secuencias continuas ensambladas

## Scaffolds  
Fragmentos más largos (máximo nivel típico en ensamblaje)

---

# 🔗 TEORÍA DE GRAFOS

- Divide reads en **kmers**
- Ejemplo: k = 4 → fragmentos de 4 nucleótidos
- Construye un grafo tipo rompecabezas
- Concepto: “caja negra” del ensamblaje

---

# 🔢 CALCULAR KMERS

Kmers = fragmentos de longitud k  
Ejemplo: 4-mers

---

# ⚙️ Código kmer.sh

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 2
#SBATCH -t 0-00:5
#SBATCH -o salida.out
#SBATCH -e error.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load jellyfish

jellyfish count -C -m 21 -s 100M -t 4 \
ERR008613_1.fastq ERR008613_2.fastq \
-o before.jf

jellyfish histo before.jf > before.histo
```

---

# ✂️ TRIMMOMATIC Y CORTE DE SINGLETOS

- Los **singletos** afectan el ensamblaje → deben eliminarse  
- Se usa **Trimmomatic (Java)**  
- Se eliminan bases con calidad < 33  

### Resultados

- **paired** → ambas lecturas pasan filtro  
- **unpaired** → solo una pasa  

---

# ℹ️ INFORMACIÓN IMPORTANTE

Datos del experimento:

- Name: ECOLI-MC  
- Accession: ERR008613  
- Organism: *E. coli* K-12 MG1655  
- Tipo: Illumina paired-end  
- Reads: 2×100 bp  
- Insert size: ~215 bp  
- Coverage: ~600×  

---

# 🧪 Código Trimmomatic

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 2
#SBATCH -t 0-00:5
#SBATCH -o salida.out
#SBATCH -e error.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load java11

java -jar /opt/ohpc/pub/apps/trimmomatic/0.38/bin/trimmomatic-0.38.jar PE \
-phred33 \
ERR008613_1.fastq ERR008613_2.fastq \
R1_paired.fastq R1_unpaired.fastq \
R2_paired.fastq R2_unpaired.fastq \
ILLUMINACLIP:/opt/ohpc/pub/apps/trimmomatic/0.38/bin/adapters/TruSeq3-PE.fa:2:30:10 \
LEADING:3 TRAILING:3 \
SLIDINGWINDOW:4:15 \
MINLEN:36
```

---

# 🔄 KMERS DESPUÉS DEL CORTE

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 2
#SBATCH -t 0-00:5
#SBATCH -o salida.out
#SBATCH -e error.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load jellyfish

jellyfish count -C -m 21 -s 100M -t 4 \
R1_paired.fastq R2_paired.fastq \
-o after.jf

jellyfish histo after.jf > after.histo
```

---

# 🧩 ENSAMBLAJE (SPAdes)

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:50
#SBATCH -o salidaensamblaje.out
#SBATCH -e errorensamblaje.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load spades

spades.py --careful -1 R1_paired.fastq -2 R2_paired.fastq -o ecoli_illumina
```

---

# 📊 QUAST (Evaluación del ensamblaje)

```
/datacnmat01/ciencias/appsbio/conda/pkgs/quast-5.2.0-py39pl5321h4e691d4_3/opt/quast-5.2.0/quast.py scaffolds.fasta -o quast_results
```

- Ejecutar con `salloc` o `sbatch`

---

# 📈 ANÁLISIS DE RESULTADOS (QUAST)

Se genera:

- Carpeta con reportes
- Archivos `.html` y `.txt`

### Métricas importantes

- Número de contigs  
- Longitud promedio  
- Número de scaffolds  
- **GC%** → 40–55% (esperado)  

### 🔑 N50

- Longitud tal que el 50% del genoma está en contigs ≥ ese valor  
- Indica calidad del ensamblaje  

### Interpretación

- Contigs >50,000 bp → buen ensamblaje (Illumina)  
- Ajustar filtros cambia N50  
- Valores altos pueden perder información  

---