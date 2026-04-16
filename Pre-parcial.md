# TALLER PREPARCIAL RESUELTO

---

# 1. DESCARGA DE SECUENCIAS DESDE NCBI

## Usando accession numbers

```bash
module load entrez-direct

efetch -db nucleotide -id AB201258.1 -format fasta > seq1.fasta
```

## Para varias secuencias

```bash
efetch -db nucleotide -id AB201258.1,XXXXXXX,YYYYYYY -format fasta > todas.fasta
```

---

# 2. CONCATENAR SECUENCIAS

```bash
cat *.fasta > secuencias_concatenadas.fasta
```

Esto une todos los archivos en uno solo.

---

# 3. CAMBIAR NOMBRES CON sed

## Antes:

>AB201258.1 Balaenoptera edeni mitochondrial DNA, complete genome

## Código:

```bash
sed -E 's/^>([^ ]+) ([^ ]+) ([^ ]+).*/>\1_\2_\3/' secuencias_concatenadas.fasta > renombrado.fasta
```

## Explicación:

- `^>` inicio del encabezado  
- `([^ ]+)` captura palabras  
- `\1_\2_\3` une con guiones bajos  
- elimina el resto del texto  

---

# 4. CREAR BASE DE DATOS BLAST

```bash
makeblastdb -in renombrado.fasta -dbtype nucl -out ballenas_db
```

---

# 5. EJECUTAR BLAST

```bash
blastn -query query.fasta -db ballenas_db -outfmt 6 -out resultado.txt
```

---

# 6. INTERPRETACIÓN BLAST

Parámetros clave:

- % identidad → similitud  
- alignment length → longitud alineada  
- e-value → significancia (menor = mejor)  
- bit score → calidad del alineamiento  

## Interpretación:

- E-value cercano a 0 → resultado significativo  
- % identidad alto (>90%) → misma especie o muy cercana  
- alineamientos largos → mayor confiabilidad  

---

# 7. CONCATENAR QUERY + BASE

```bash
cat renombrado.fasta query.fasta > combinado.fasta
```

---

# 8. ALINEAMIENTO MUSCLE (SBATCH)

## Script

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 10
#SBATCH -t 0-00:20
#SBATCH -o salida.out
#SBATCH -e error.err

module load muscle/3.8.31

muscle -in combinado.fasta -out alineado.fasta
```

## Ejecutar

```bash
sbatch script.sh
```

---

# 9. ÁRBOL DE MÁXIMA VEROSIMILITUD

```bash
module load iqtree

iqtree -s alineado.fasta -m TEST -bb 1000 -pre arbol
```

---

# 10. ¿CUÁNTAS SECUENCIAS TIENEN UN SOLO EXÓN?

## Idea:
Contar encabezados SIN comas

```bash
grep "^>" proteinas.fasta | grep -vc ","
```

## Explicación:

- `grep "^>"` → encabezados  
- `grep -v ","` → elimina los que tienen varios exones  
- `-c` → cuenta  

---

# 11. SECUENCIA MÁS LARGA (UN EXÓN)

```bash
grep "^>" proteinas.fasta | grep -v "," | \
sed -E 's/.* ([0-9]+)-([0-9]+).*/\1 \2/' | \
awk '{len = ($1 > $2) ? $1 - $2 : $2 - $1; print len}' | \
sort -nr | head -1
```

## Explicación:

- extrae posiciones  
- calcula longitud  
- ordena  
- toma la mayor  

---

# 12. ¿POR QUÉ PROTEÍNAS NO TIENEN INTRONES?

Las secuencias de proteínas no tienen intrones porque:

- ya están traducidas  
- los intrones solo existen en ADN  
- durante el procesamiento del ARN (splicing) se eliminan  
- la proteína final solo contiene exones traducidos  

---

# CONCLUSIÓN

Se aplicaron:

- descarga de datos (NCBI)  
- manipulación de FASTA  
- uso de sed, awk, grep  
- alineamiento  
- análisis filogenético  

---