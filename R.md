# 📊 Análisis de datos en R: limpieza, visualización y exportación

---

# 🧠 1. Limpieza de datos con funciones

## ❌ Forma inicial (menos reutilizable)

```r
rmindeter <- function(frecuencia){
  x <- frecuencia[frecuencia$Var1 != "Indeterminado", ]
  return(x)
}

frecuencias_limpias <- lapply(frecuencias, rmindeter)
```

### 🔎 ¿Qué hace este código?
- Elimina filas donde `Var1 == "Indeterminado"`
- Se aplica a una lista de dataframes (`frecuencias`) usando `lapply`

---

## ⚠️ Problema conceptual

👉 Primero se creó la lógica directamente dentro de la función sin pensar en reutilización  

---

## ✅ Forma correcta (buena práctica)

```r
filtrar <- function(x){
  z <- subset(x, x$Var1 != "Indeterminado")
  return(z)
}

frecuencias_limpias <- lapply(frecuencias, filtrar)
```

### ✔ ¿Por qué es mejor?
- Función genérica reutilizable  
- Más clara  
- Se puede aplicar a otros datasets  

---

# 🔢 2. Generación de datos

```r
x <- matrix(rnorm(30), nrow = 5, ncol = 6)
```

### 🔎 ¿Qué hace?
- `rnorm(30)` → genera 30 valores aleatorios (distribución normal)
- `matrix()` → organiza los datos en una matriz 5x6  

---

# 💾 3. Exportar resultados a archivo

```r
sink('Basededatosd_human.txt')
print(x)
sink()
```

### 🔎 ¿Qué hace?
- Redirige la salida de R a un archivo `.txt`
- Todo lo que se imprima se guarda ahí  

---

# 🎨 4. Personalización de gráficos

```r
mynamestheme <- theme(
  plot.title = element_text(size = 16, hjust = 0.5)
)
```

### 🔎 ¿Qué hace?
- Centra el título (`hjust = 0.5`)
- Aumenta el tamaño del texto  

---

# 📈 5. Gráficos de supervivencia

## 📊 Supervivencia 30

```r
pdf("supervivencia_30.pdf")

plot_30 <- ggplot(table_28_30, aes(x = Age, y = lx_30, color = lx_30)) +
  geom_line() +
  geom_point() +
  theme(panel.background = element_rect(fill = "white", colour = "black")) +
  mynamestheme +
  ggtitle("Supervivencia 30") +
  ylab("Survival") +
  xlab("Age")

print(plot_30)
dev.off()
```

---

## 📊 Supervivencia 25

```r
pdf("supervivencia_25.pdf")

plot_25 <- ggplot(table_28_25, aes(x = Age, y = lx_25, color = lx_25)) +
  geom_line() +
  geom_point() +
  theme(panel.background = element_rect(fill = "white", colour = "black")) +
  mynamestheme +
  ggtitle("Supervivencia 25") +
  ylab("Survival") +
  xlab("Age")

print(plot_25)
dev.off()
```

---

## 📊 Supervivencia 20

```r
pdf("supervivencia_20.pdf")

plot_20 <- ggplot(table_28_20, aes(x = Age, y = lx_20, color = lx_20)) +
  geom_line() +
  geom_point() +
  theme(panel.background = element_rect(fill = "white", colour = "black")) +
  mynamestheme +
  ggtitle("Supervivencia 20") +
  ylab("Survival") +
  xlab("Age")

print(plot_20)
dev.off()
```

---

# ⚠️ IMPORTANTE (MUY COMÚN)

- ✔ Usar `print()` dentro de `pdf()`  
- ✔ Cerrar con `dev.off()`  

👉 Si no haces esto → el archivo queda vacío  

---

# 🔗 6. Integración de datos

```r
table_28 <- merge(table_28_20, table_28_25, by = "Age", all.x = TRUE)
table_28_all <- merge(table_28, table_28_30, by = "Age", all.x = TRUE)
```

### 🔎 ¿Qué hace?
- Une tablas por la variable `Age`
- `all.x = TRUE` → mantiene todos los datos del primer dataset  

---

# 🔄 7. Transformación a formato largo

```r
library(dplyr)
library(tidyr)

df_sr <- table_28_all %>%
  select(Age, lx_20, lx_25, lx_30) %>%
  gather(key = "variable", value = "value", -Age)

head(df_sr)
```

### 🔎 ¿Qué hace?
- Convierte datos de formato ancho → largo  
- Necesario para `ggplot`  

---

# 📊 8. Gráfico comparativo de tratamientos

```r
pdf("supervivencia_tratamientos.pdf")

ggplot(df_sr, aes(x = Age, y = value, color = variable)) +
  geom_line() +
  geom_point() +
  theme(panel.background = element_rect(fill = "white", colour = "black")) +
  mynamestheme +
  ggtitle("Supervivencia según tratamiento") +
  ylab("Survival") +
  xlab("Age")

dev.off()
```

---

# 📂 9. Descarga de resultados desde HPC

```bash
scp -i bio.pt.pem -P 53841 \
bio.pt@loginpub-hpc.urosario.edu.co:/home/bio.pt/data/marianarozor/clases/4/supervivencia_25.pdf \
/mnt/c/Users/Mariana\ Rozo/Downloads/
```

```bash
scp -i bio.pt.pem -P 53841 \
bio.pt@loginpub-hpc.urosario.edu.co:/home/bio.pt/data/marianarozor/clases/4/supervivencia_20.pdf \
/mnt/c/Users/Mariana\ Rozo/Downloads/
```

```bash
scp -i bio.pt.pem -P 53841 \
bio.pt@loginpub-hpc.urosario.edu.co:/home/bio.pt/data/marianarozor/clases/4/supervivencia_30.pdf \
/mnt/c/Users/Mariana\ Rozo/Downloads/
```

---

# 🧠 10. Flujo completo del análisis

1. Limpieza de datos (funciones)  
2. Generación / carga de datos  
3. Análisis  
4. Visualización  
5. Exportación a PDF  
6. Transferencia desde HPC  

---

# 🚀 Conclusión

- Las funciones permiten reutilizar código  
- `ggplot2` facilita visualización clara  
- El uso de HPC permite escalar análisis  
- Exportar correctamente evita errores comunes  

---
