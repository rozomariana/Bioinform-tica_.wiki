# Secuenciación PacBio – Apuntes completos

## Fundamento de PacBio

PacBio (Pacific Biosciences) utiliza la tecnología **SMRT (Single Molecule Real-Time sequencing)**.

* Secuencia **una sola molécula de ADN en tiempo real**
* Detecta fluorescencia cuando se incorporan nucleótidos
* Genera **lecturas largas**
* En HiFi: alta precisión (≈ Q20 o más)

Además:

* No requiere amplificación (como PCR)
* Permite obtener lecturas mucho más largas que Illumina
* Es útil para ensamblajes completos (genomas)

---

## Multiplexado y barcodes

El **multiplexado** consiste en mezclar varias muestras en una sola corrida.

* Se asigna una **secuencia de ADN específica antes de mezclar**
* Funciona como un **primer que se une al fragmento**
* Ese fragmento pequeño es el **barcode**
* Permite identificar de qué muestra viene cada lectura

### Diferencias de barcode

* **Barcode de secuenciación**:

  * Identifica muestras dentro de una corrida
  * Se usa para demultiplexar

* **Barcode de identificación de especies**:

  * Identifica organismos
  * No es lo mismo que el de secuenciación

---

## Recursos

* https://www.pacb.com/connect/datasets/

---

## Archivos de salida en PacBio

* `.bam`
* `.fasta`
* (también se puede generar `.fastq`)

El `.bam` puede venir de:

* PacBio directamente
* Procesos de mapeo

---

## Demultiplexado

Se obtienen archivos independientes por individuo usando **LIMA**:

https://lima.how/get-started.html

* Detecta barcodes automáticamente
* Realiza demultiplexado
* Puede demorarse bastante
* Usa una base de datos de barcodes que ya viene con PacBio

---

## Conversión de BAM a FASTQ

Primero usar `salloc` y cargar el módulo.

El `.bam` se origina de:

* PacBio
* o procesos de mapeo

### Comando

```bash
bam2fastq -o pacbio_reads.fastq m64004_210929_143746.bc2008.bam
```

### Imagen

```markdown
![bam2fastq](https://github.com/user-attachments/assets/9e02db70-39bc-42be-b841-e781459e84cf)
```

---

## Nota

* 1 contig = una sola secuencia continua

---

## Control de calidad

Depende del tipo de secuenciación:

* Illumina → FastQC
* Nanopore y PacBio → NanoPlot

### Comando

```bash
/datacnmat01/ciencias/appsbio/conda/envs/VirDetector/bin/NanoPlot --fastq pacbio_reads.fastq -o nanoplot_out
```

* Genera HTML y `stats.txt`

### Imagen

```markdown
![nanoplot](https://github.com/user-attachments/assets/e53eacd3-63cf-45ca-9a05-1f0f52ffe799)
```

---

## Calidad

* Illumina: Q30 = bueno
* PacBio HiFi: Q20 = bueno

Esto se debe a:

* Diferente tecnología
* Conversión logarítmica del score de calidad

Importante:

* PacBio tiene lecturas más largas que Illumina
* La interpretación del quality score cambia según la tecnología

Ejemplo:

```markdown
![calidad](https://github.com/user-attachments/assets/da287908-5c71-4530-a923-3467a7ac9eb2)
```

---

## Proceso de filtrado

En PacBio:

* Se eliminan adaptadores automáticamente
* No se usa Trimmomatic
* Se filtra principalmente por longitud

Además:

* PacBio incluye barcodes en una base de datos
* LIMA identifica y elimina los barcodes
* No es necesario especificar adaptadores manualmente (son estándar)

---

## Estadísticas iniciales

```bash
/datacnmat01/ciencias/appsbio/conda/envs/nanopack/bin/seqkit stats pacbio_reads.fastq
```

---

## Filtrado

```bash
/datacnmat01/ciencias/appsbio/conda/envs/nanopack/bin/seqkit seq -m 1000 pacbio_reads.fastq -g > pacbio_filtered.fastq
/datacnmat01/ciencias/appsbio/conda/envs/nanopack/bin/seqkit seq -m 1000 pacbio_reads.fastq -g > pacbio_filtered.fa
```

* `-g` elimina gaps
* Se cambia la longitud mínima

---

## Nuevas estadísticas

```bash
/datacnmat01/ciencias/appsbio/conda/envs/nanopack/bin/seqkit stats pacbio_filtered.fastq
```

---

## Ensamblaje

### Configuración

* sbatch
* Flye
* 16 núcleos
* 20 minutos
* `-t` = paralelización (usar mismo número de núcleos)

---

## Comparación de ensambladores

* https://github.com/mikolmogorov/Flye
* https://github.com/PacificBiosciences/HiFi-MAG-WDL

---

## Ensamblaje con Flye

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 16
#SBATCH -t 0-00:20
#SBATCH -o salida_fly1.out
#SBATCH -e error_fly1.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load python/3.6.6

/opt/ohpc/pub/compiler/python/3.6.6/bin/flye --pacbio-hifi pacbio_filtered.fastq --out-dir resultados_flye -t 16
```

Nota:

* Para usar QUAST, hay que entrar a la carpeta donde quedó el ensamblaje

---

## Ensamblaje con HiFi

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 16
#SBATCH -t 0-00:20
#SBATCH -o salida_fly.out
#SBATCH -e error_fly.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

/datacnmat01/ciencias/appsbio/conda/envs/appsbioNano/bin/hifiasm -o ensamblaje_hifi.asm -t 16 pacbio_filtered.fastq
```

---

## Evaluación con QUAST

### Flye

```bash
/datacnmat01/ciencias/appsbio/conda/pkgs/quast-5.2.0-py39pl5321h4e691d4_3/opt/quast-5.2.0/quast.py assembly.fasta -o quast_fly_ensamblaje
```

```markdown
![flye](https://github.com/user-attachments/assets/ddde4102-2999-4035-bf2b-08e10cf9a1b1)
```

---

### HiFi

```bash
/datacnmat01/ciencias/appsbio/conda/pkgs/quast-5.2.0-py39pl5321h4e691d4_3/opt/quast-5.2.0/quast.py ecoli.asm.fasta -o quast_hifi_ensamblaje
```

```markdown
![hifi](https://github.com/user-attachments/assets/bcdda19a-bdff-40a7-9456-f51de4cce528)
```

---

## Conclusión

* HiFi es específico para PacBio HiFi
* En este caso fue mejor (generó 1 contig)
* Flye se usa más para otros tipos como CLR

El uso depende del tipo de secuenciación.


