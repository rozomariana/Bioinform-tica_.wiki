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

