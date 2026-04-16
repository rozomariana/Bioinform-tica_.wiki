# 🧬 Pipeline completo: Alineamientos (CLUSTALW vs MUSCLE) + Árboles filogenéticos

---

# 🎯 OBJETIVO

- Alinear secuencias (Sanger → FASTA)
- Comparar métodos:
  - CLUSTALW
  - MUSCLE
- Evaluar calidad del alineamiento
- Construir árboles:
  - Neighbor Joining (NJ)
  - Máxima Verosimilitud (ML)

---

# 📂 1. Subir archivos al cluster

```bash
scp -i bio.pt.pem -P 53841 secuencias.fasta \
bio.pt@loginpub-hpc.urosario.edu.co:/home/bio.pt/data/usuario
```

---

# 📁 2. Organización en el cluster

```bash
ssh -i bio.pt.pem -p 53841 bio.pt@loginpub-hpc.urosario.edu.co

mkdir alineamientos
mv secuencias.fasta alineamientos/
cd alineamientos
```

---

# ⚙️ 3. Asignar recursos

```bash
salloc -p normal -N 1 -n 2 -t 0-00:20
```

---

# 🔵 PARTE 1: CLUSTALW

---

## 📦 4. Cargar módulo

```bash
module avail clustalw
module load clustalw/2.1
```

---

## ▶️ 5. Ejecutar CLUSTALW (modo interactivo)

```bash
clustalw2
```

### Pasos dentro del programa:

1. **Option 1 → Input file**
   - Escribir: `secuencias.fasta`

2. **Option 2 → Multiple Alignments**

3. **Option 1 → Do complete alignment (slow/accurate)**

4. Aceptar nombres por default:
   - `.aln` → alineamiento
   - `.dnd` → árbol guía

---

## 🔎 ¿Qué hace CLUSTALW?

- Alineamiento progresivo
- Primero hace árbol guía
- Luego alinea secuencias paso a paso

---

## 🚨 🔥 PARTE CLAVE (LO QUE DIJO LA PROFE)

👉 **REVISAR EL ALINEAMIENTO VISUALMENTE**

¿Por qué?

- Para verificar:
  - gaps coherentes  
  - regiones conservadas  
  - errores  

👉 Esto se hace en:
- **Geneious**
- o cualquier visor de alineamientos  

---

## 🧠 ¿Cómo saber si el alineamiento está bien?

✔ Columnas conservadas alineadas  
✔ Pocos gaps innecesarios  
✔ Regiones similares coinciden  

❌ Señales de MAL alineamiento:
- gaps caóticos  
- secuencias desplazadas  
- regiones conservadas desalineadas  

---

# 🌳 6. Árbol NJ con CLUSTAL

```bash
clustalw2
```

### Pasos:

1. Opción 4 → Phylogenetic trees  
2. Opción 1 → Input alignment (`.aln`)  
3. Opción 6 → activar formato Nexus  
4. Opción 4 → Draw tree  

---

## 📁 Archivos generados

- `.ph` → árbol  
- `.nexus` → para software  

---

## 🔎 ¿Para qué sirve NJ?

- Método rápido  
- Basado en distancias  
- Exploratorio  

---

# 🟢 PARTE 2: MUSCLE

---

## 📦 7. Cargar módulo

```bash
module avail muscle
module load muscle/3.8.31
```

---

## ▶️ 8. Ejecutar MUSCLE

```bash
muscle -in secuencias.fasta -out aln_muscle.fasta
```

---

## 🔎 ¿Qué hace MUSCLE?

- Alineamiento iterativo  
- Más preciso que CLUSTALW  
- Optimiza varias veces  

---

## ⚖️ Diferencia clave

| CLUSTALW | MUSCLE |
|--------|-------|
| Progresivo | Iterativo |
| Más antiguo | Más moderno |
| Menos preciso | Más preciso |

---

## 🚨 🔥 MISMA PARTE CRÍTICA

👉 **REVISAR VISUALMENTE EL ALINEAMIENTO**

✔ Comparar:
- CLUSTAL vs MUSCLE  
- detectar diferencias  

---

# 🌳 9. Árbol en Geneious

- Importar alineamientos  
- Construir NJ  
- Comparar topologías  

👉 Pregunta clave:
**¿Cambian las relaciones?**

---

# 🔬 PARTE 3: MÁXIMA VEROSIMILITUD (IQ-TREE)

---

## 📌 10. Preparar datos

### ✔ Incluir OUTGROUP

- Secuencia externa  
- Permite enraizar el árbol  

---

## 📌 11. Concatenar secuencias

```bash
cp /ruta/FASconCAT-G_v1.05.1.pl .
```

```bash
./FASconCAT-G_v1.05.1.pl -n -p -s
```

---

## 🔎 ¿Qué hace FASconCAT?

- Une múltiples alineamientos  
- Genera:
  - matriz concatenada  
  - formatos:
    - Nexus
    - Phylip  

---

## 📁 Output importante

```
FcC_supermatrix.phy
```

---

# 🌳 12. Árbol ML con IQ-TREE

```bash
module load iqtree/1.6.12

iqtree -s FcC_supermatrix.phy -m TEST -bb 1000 -pre tree_clustal
```

---

## 📖 Explicación

- `-s` → archivo de entrada  
- `-m TEST` → selecciona mejor modelo evolutivo  
- `-bb 1000` → bootstrap (soporte estadístico)  
- `-pre` → prefijo de salida  

---

## 📁 Output

- `.treefile` → árbol final  
- `.log` → detalles  
- `.iqtree` → modelo usado  

---

# 📊 13. Interpretación del árbol

## 🔎 Bootstrap

| Valor | Interpretación |
|------|--------------|
| >90 | muy confiable |
| 70–90 | aceptable |
| <70 | débil |

---

## 🔎 ¿Qué evaluar?

- Clados consistentes  
- Posición del outgroup  
- Cambios entre métodos  

---

# ⚠️ 14. Comparación FINAL

👉 CLUSTAL vs MUSCLE vs ML

Preguntas clave:

- ¿Cambia el alineamiento?  
- ¿Cambia el árbol?  
- ¿Qué método es más confiable?  

---

# 🚀 15. Flujo completo

1. Subir secuencias  
2. Alinear (CLUSTAL / MUSCLE)  
3. 🔥 VALIDAR visualmente  
4. Árbol NJ  
5. Añadir outgroup  
6. Concatenar  
7. Árbol ML (IQ-TREE)  
8. Interpretar  

---

# 🎯 CONCLUSIÓN CLAVE

👉 El paso MÁS importante (profe):

**VALIDAR EL ALINEAMIENTO VISUALMENTE**

Porque:
- TODO el análisis depende de eso  
- Un mal alineamiento = árbol incorrecto  

---