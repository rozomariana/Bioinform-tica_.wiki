# 🔧 Búsqueda y reemplazo en Atom

Para cambiar una palabra por otra en Atom, utiliza el panel **"Buscar y reemplazar"**:

- `Ctrl + F` → Buscar  
- `Ctrl + Shift + F` → Buscar en todo el proyecto  

**Acento circunflejo (^):**
```
Alt Gr + tecla ^
```
```
Alt Gr + tecla \
```
### Expresiones

**Find All:**
```
^(>\S+)\s+(\w+)\s+(\w+).*
```

**Replace:**
```
$1_$2_$3
```

```
(^\>.+)(\|)(\w+\.\w)(\w....)(\w+....)(.*)
__
```

---
# COMANDOS BÁSICOS BIOINFORMÁTICA (PARCIAL)

## Descargar archivos con SCP

### Fuera de la universidad
````
scp -i bio.pt.pem -P 53841 bio.pt@loginpub-hpc.urosario.edu.co:/ruta/del/archivo /ruta/local/de/destino
````
### Dentro de la universidad
````
scp -i bio.pt.pem -P 37022 bio.pt@login01-hpc.urosario.edu.co:/ruta/del/archivo /ruta/local/de/destino
````
---

## Subir archivos al cluster
````
scp -i bio.pt.pem -P 53841 archivo.txt bio.pt@loginpub-hpc.urosario.edu.co:/ruta/destino
````
---

## Subir carpeta
````
scp -i bio.pt.pem -P 53841 -r carpeta/ bio.pt@loginpub-hpc.urosario.edu.co:/ruta/destino
````
---

## Descargar carpeta
````
scp -i bio.pt.pem -P 53841 -r bio.pt@loginpub-hpc.urosario.edu.co:/ruta/carpeta /ruta/local
````
---

## Comandos básicos
````
ls

pwd

cd carpeta/

mkdir carpeta

rm archivo.txt

rm -r carpeta/
````
---

## Contar líneas
````
wc -l archivo.txt
````
---

## Ver archivo
````
head archivo.txt
````
````
tail archivo.txt
````
---

## Buscar texto
````
grep "texto" archivo.txt
````
---
````
## FASTA
````
### Contar secuencias
````
grep "^>" archivo.fasta | wc -l
````
---

### Ver encabezados
````
grep "^>" archivo.fasta
````
---

### Obtener solo secuencias
````
grep -v "^>" archivo.fasta
````
---

### Longitud total
````
grep -v "^>" archivo.fasta | wc -c
````
---

### Longitud por secuencia
````
awk '/^>/ {if (l) print l; l=0; next} {l+=length($0)} END {print l}' archivo.fasta
````
---

### Longitud máxima
````
awk '/^>/ {if (l) print l; l=0; next} {l+=length($0)} END {print l}' archivo.fasta | sort -nr | head -1
````
---

## Pasar secuencias a una sola línea
````
awk '/^>/ {printf("\n%s\n",$0); next} {printf("%s",$0)} END {printf("\n")}' archivo.fasta
````
---

## Concatenar archivos
````
cat archivo1.fasta archivo2.fasta > combinado.fasta
````
---

## Ordenar
````
sort archivo.txt 
````
````
sort -nr archivo.txt
````
---

## Eliminar duplicados
````
sort archivo.txt | uniq
````
---

## Reemplazar texto
````
sed 's/viejo/nuevo/g' archivo.txt
````
---

## Pipes
````
grep "^>" archivo.fasta | wc -l
````

PRE-PARCIAL 

# 🧬 BLAST - Creación de bases de datos

```bash
makeblastdb -in output.fasta -dbtype nucl -out mi_base
makeblastdb -in limpio.fasta -dbtype prot -out db_ballenas
```

---

# 📊 Conteo de exones

```bash
grep '^>' proteinas.fasta | grep -vc ''
```

---

# 📏 Conteo de longitud

```bash
grep '^>' proteinas.fasta | grep -v ',' | \
sed -E 's/.* ([0-9]+)-([0-9]+).*/\1 \2/' | \
awk '{len = ($2 > $1) ? $2 - $1 : $1 - $2; print len, $0}' | \
sort -nr | head -1
```

---

# 🔗 Concatenar archivos

```bash
# archivo original
limpio.fasta

# crear nuevo archivo concatenado
cat limpio.fasta query.fasta > combinado.fasta
```

```bash
grep '^>' limpio.fasta | wc -l
grep '^>' combinado.fasta | wc -l
```

```bash
cat limpio.fasta > combinado.fasta
cat query.fasta >> combinado.fasta
```

```bash
awk '1' limpio.fasta query.fasta > combinado.fasta
```

---

# 🌳 El Proceso del Bootstrap (Las 1,000 réplicas)

Cuando en un programa (como MEGA, RAxML o IQ-TREE) seleccionas **"1,000 bootstrap replicates"**, el software no analiza los datos tal cual, sino que hace lo siguiente:

1. **Muestreo con reemplazo**  
   Se crean nuevas matrices seleccionando columnas al azar del alineamiento original. Algunas se repiten, otras desaparecen.

2. **Pseudoréplica**  
   Cada nueva matriz tiene el mismo tamaño, pero distinta composición.

3. **Repetición masiva**  
   Se generan ~1,000 árboles diferentes.

4. **Árbol de consenso**  
   Si una rama aparece en 950/1000 árboles → recibe soporte **95%**.

**¿Para qué sirve?**  
Determina si el árbol es robusto o depende de ruido en los datos.

---

# ⚖️ Verosimilitud vs. Bayesiano

## 🔬 Máxima Verosimilitud (ML)

- Busca el árbol que hace los datos más probables.
- Usa modelos evolutivos (Jukes-Cantor, GTR).
- **No usa información previa**.
- Resultado: el mejor árbol basado solo en los datos actuales.

---

## 🧠 Inferencia Bayesiana

- Usa **probabilidad a priori (Prior)**.
- Incorpora información previa (fósiles, relaciones conocidas).
- Usa algoritmos MCMC.

**Resultado:**  
El árbol más probable considerando:
- Datos actuales  
- Conocimiento previo  

---

### 🧾 Resumen

- **ML:** “Estos datos se explican mejor con este árbol.”  
- **Bayesiano:** “Dado lo que ya sabíamos + estos datos, este es el árbol más creíble.”

---

# 🌿 Métodos de construcción de árboles

- **Basados en distancias (NJ, UPGMA):**  
  Rápidos, usan similitud global.

- **Máxima Verosimilitud (ML):**  
  Basado en modelos evolutivos.

- **Inferencia Bayesiana:**  
  Usa datos + información previa.

---

# 🔁 Validación por Bootstrap

1. **Pseudoréplicas** → matrices nuevas con reemplazo  
2. **Análisis** → un árbol por réplica  
3. **Soporte** → frecuencia de aparición  
4. **Interpretación**  
   - >70–80% → relación confiable  

