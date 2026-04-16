# 📊 11. Valores esperados e interpretación de parámetros BLAST

Después de ejecutar un BLAST, es **CRÍTICO saber interpretar los valores** para decidir si un hit es biológicamente relevante o ruido.

---

## 🔑 Parámetros clave y valores esperados

### 🧬 1. % Identidad (`% identity`)

| Rango | Interpretación |
|------|--------------|
| > 90% | Secuencias muy similares (misma especie o cercanas) |
| 70–90% | Homología moderada (genes conservados) |
| 50–70% | Homología lejana |
| < 50% | Posible coincidencia débil o no significativa |

👉 En tu caso:
- 72–75% → homología moderada (esperado entre insecto vs araña)  

---

### 📏 2. Longitud de alineamiento (`alignment length`)

| Valor | Interpretación |
|------|--------------|
| Largo (>300 bp) | Alineamiento confiable |
| Medio (100–300 bp) | Parcial pero útil |
| Corto (<50 bp) | Poco confiable |

👉 En tu BLAST:
- 747 bp → MUY buen alineamiento  
- 453 bp → buen alineamiento  
- 20–30 bp → probablemente ruido  

---

### ⚠️ 3. E-value (valor esperado)

🔴 **El parámetro MÁS importante**

| E-value | Interpretación |
|--------|--------------|
| < 1e-50 | Excelente (muy significativo) |
| < 1e-10 | Muy bueno |
| < 1e-5 | Aceptable |
| > 0.01 | No significativo |

👉 En tus resultados:

- `2.33e-57` → 🔥 extremadamente significativo  
- `1.82e-53` → 🔥 excelente  
- `0.33 – 4.2` → ❌ no confiable  

---

### 🏆 4. Bit Score

| Valor | Interpretación |
|------|--------------|
| > 200 | Excelente |
| 100–200 | Bueno |
| 50–100 | Moderado |
| < 50 | Débil |

👉 En tu BLAST:

- 220 → excelente  
- 207 → muy bueno  
- ~30 → bajo (ruido)  

---

### 🧩 5. Mismatches y gaps

- **Mismatches bajos** → mejor alineamiento  
- **Muchos gaps** → posible divergencia evolutiva  

👉 En especies distantes:
✔ Es normal ver más mismatches  

---

## 🧠 12. Cómo decidir si un hit es REAL

Un hit es confiable si cumple:

✔ E-value bajo (<1e-5)  
✔ Bit score alto (>100)  
✔ Longitud larga (>100 bp)  
✔ Identidad razonable (>70%)  

---

## ❌ Ejemplo de hits NO confiables (en tu BLAST)

```
E-value: 4.2
Bit score: 30.7
Length: 16–30 bp
```

👉 Interpretación:
- Coincidencias cortas
- Posible ruido estadístico
- No usar para conclusiones biológicas  

---

## ✅ Ejemplo de hits confiables

```
Contig3385
Identidad: 72%
Longitud: 747 bp
E-value: 2.33e-57
Bit score: 220
```

👉 Interpretación:
- Homología real
- Gen conservado
- Resultado biológicamente relevante  

---

## ⚖️ 13. Relación entre parámetros

- ↓ E-value = ↑ confianza  
- ↑ Bit score = ↑ calidad  
- ↑ longitud = ↑ confiabilidad  
- ↑ identidad = ↑ similitud evolutiva  

---

## 🔬 14. ¿Qué deberías esperar en TU análisis?

Dado que comparas:

🦋 insecto vs 🕷️ araña  

👉 Esperado:
- Identidad: 65–80%  
- E-value: muy bajo en genes conservados  
- Algunos hits cortos irrelevantes  

---

## 🚀 15. Regla de oro en BLAST

👉 **Nunca confíes en un solo parámetro**

Siempre evaluar:

✔ E-value  
✔ Bit score  
✔ Longitud  
✔ Contexto biológico  

---

## 🎯 Conclusión interpretativa

- Tu BLAST detecta correctamente el gen **Hsp90**
- Los mejores hits muestran:
  - Conservación evolutiva
  - Función esencial
- Hits cortos → deben descartarse  

---