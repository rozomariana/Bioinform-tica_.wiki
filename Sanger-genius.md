# 🧬 Pipeline Sanger en Geneious: Importación, limpieza, ensamblaje y consenso

---

# 📥 1. Importar secuencias (.ab1)

## 📌 Paso

Ir a:

```
File → Import → Folder
```

Seleccionar la carpeta con archivos `.ab1`

👉 Elegir opción:
```
Keep sequences separated
```

---

## 🔎 ¿Por qué se hace?

- Cada archivo `.ab1` contiene:
  - Secuencia
  - Cromatograma (calidad por base)
- Mantenerlas separadas permite:
  - Control individual de calidad
  - Identificar forward y reverse  

---

# 🧬 2. Estructura de los nombres

Ejemplo:

```
CP_xxxx-xxx_<code>_<marker>_A01.ab1
```

## 🔎 Interpretación

- `CP_xxxx-xxx` → individuo  
- `<marker>` → gen (mitocondrial o nuclear)  
- `A01` → posición/placa  

---

## 📌 Importante

👉 Por cada individuo hay:

- 1 secuencia **forward**
- 1 secuencia **reverse**

---

# 🎯 3. Objetivo del análisis

👉 Construir una **secuencia consenso por individuo**

Esto se logra:
- corrigiendo errores
- combinando forward + reverse  

---

# ✂️ 4. Filtrado de calidad (TRIMMING)

## 📌 Paso

Seleccionar todas las secuencias:

```
Trim Ends → Annotate new trimmed regions
```

(usar parámetros por defecto)

---

## 🔎 ¿Qué hace?

- Recorta extremos de baja calidad  
- Identifica regiones confiables  

---

## ⚠️ ¿Por qué se quita?

Las secuencias Sanger tienen:

- ❌ Ruido al inicio  
- ❌ Ruido al final  
- ❌ Picos poco definidos en cromatogramas  

👉 Esto ocurre porque:
- la reacción no es estable al inicio  
- la señal se degrada al final  

---

## 🧠 Resultado

✔ Solo se conservan nucleótidos confiables  
✔ Mejora el ensamblaje  
✔ Evita errores en consenso  

---

# 🔗 5. Ensamblaje (Assembly)

## 📌 Paso

```
Align/Assemble → De novo Assemble
```

Usar parámetros por defecto  

---

## 🔎 ¿Qué hace?

- Junta forward + reverse  
- Construye una secuencia más larga  
- Corrige errores entre ambas  

---

## ⚠️ Punto clave

👉 Geneious agrupa secuencias por nombre  

Por eso debes:
- verificar nombres  
- asegurar que forward/reverse del mismo individuo coincidan  

---

# 🧬 6. Secuencia consenso

## 🔎 ¿Qué es?

- Secuencia final corregida  
- Resultado del ensamblaje  
- Representa el individuo  

---

## ✔ Ventajas

- Menos errores  
- Mayor longitud  
- Mayor confiabilidad  

---

# 📤 7. Exportar secuencias

## 📌 Paso

```
File → Export → Consensus
```

Guardar como:

```
FASTA (.fasta)
```

---

## 🔎 ¿Por qué FASTA?

- Formato estándar en bioinformática  
- Compatible con:
  - BLAST
  - R
  - Python
  - MEGA  

---

## 📌 Resultado

👉 Un solo archivo con todas las secuencias  

---

# ✏️ 8. Renombrar secuencias (Atom)

## 🔎 Problema

Los nombres generados por Geneious:

- ❌ largos  
- ❌ poco claros  
- ❌ difíciles de analizar  

---

## 📌 Solución

Editar en **Atom** usando:

- Buscar y reemplazar  
- Expresiones regulares  

---

## 🎯 Objetivo

- nombres limpios  
- identificables  
- consistentes  

Ejemplo:

```
>Individuo1_COI
>Individuo2_ITS
```

---

# 🧠 9. Flujo completo del análisis

1. Importar archivos `.ab1`  
2. Revisar nombres  
3. Recortar baja calidad (trimming)  
4. Ensamblar secuencias (forward + reverse)  
5. Generar consenso  
6. Exportar a FASTA  
7. Renombrar secuencias  

---

# ⚠️ 10. Errores comunes

- ❌ No hacer trimming → errores en secuencia  
- ❌ Mezclar individuos → ensamblajes incorrectos  
- ❌ No revisar cromatogramas  
- ❌ Nombres inconsistentes  

---

# 🔬 11. Concepto clave: calidad en Sanger

👉 Cada base tiene una calidad asociada  

- Alta calidad → picos claros  
- Baja calidad → picos difusos  

---

## 🎯 Regla de oro

👉 **Siempre limpiar antes de ensamblar**

---

# 🚀 Conclusión

- El trimming elimina ruido experimental  
- El ensamblaje combina evidencia (forward + reverse)  
- El consenso reduce errores  
- El resultado final es una secuencia confiable para análisis posteriores  

---