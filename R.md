# 📊 Análisis en R + HPC + Visualización de Supervivencia

---

# 🧠 1. Buenas prácticas en R: uso de funciones

## ❌ Forma menos eficiente (filtrar directo)

```r
rmindeter <- function(frecuencia){
  x <- frecuencia[frecuencia$Var1 != "Indeterminado", ]
  return(x)
}

frecuencias_limpias <- lapply(frecuencias, rmindeter)
```

---

## ✅ Forma correcta (función reutilizable)

👉 La idea de una función es reutilizarla en diferentes contextos

```r
filtrar <- function(x){
  z <- subset(x, x$Var1 != "Indeterminado")
  return(z)
}

frecuencias_limpias <- lapply(frecuencias, filtrar)
```

✔ Ventajas:
- Código reutilizable  
- Más limpio  
- Más fácil de mantener  

---

# 🔢 2. Generación de datos

```r
x <- matrix(rnorm(30), nrow = 5, ncol = 6)
```

- `rnorm()` → genera datos con distribución normal  
- `matrix()` → organiza en matriz  

---

# 💾 3. Exportar datos a archivo

```r
sink('Basededatosd_human.txt')
print(x)
sink()
```

✔ `sink()` redirige la salida de R a un archivo  

---

# 🎨 4. Mejora de gráficos con ggplot2

## Tema personalizado

```r
mynamestheme <- theme(
  plot.title = element_text(size = 16, hjust = 0.5)
)
```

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

# 🔗 6. Integración de datos

## Merge de tablas

```r
table_28 <- merge(table_28_20, table_28_25, by = "Age", all.x = TRUE)
table_28_all <- merge(table_28, table_28_30, by = "Age", all.x = TRUE)
```

---

## Transformación a formato largo

```r
library(dplyr)
library(tidyr)

df_sr <- table_28_all %>%
  select(Age, lx_20, lx_25, lx_30) %>%
  gather(key = "variable", value = "value", -Age)

head(df_sr)
```

---

# 📊 7. Gráfico comparativo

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

# 📦 8. Carga de módulos en HPC (si aplica)

```bash
module load R
module load gcc
```

👉 Dependiendo del cluster también puede ser:

```bash
module load R/4.2.0
```

---

# 🚀 9. Ejecución en cluster (SLURM)

## Script ejemplo

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 2
#SBATCH -t 0-00:10
#SBATCH -o salida_R.out
#SBATCH -e error_R.err

module load R

Rscript analisis_supervivencia.R
```

---

# 📂 10. Descargar resultados desde el cluster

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

# ⚠️ Errores comunes y soluciones

- ❌ No usar `print()` dentro de `pdf()` → el gráfico no se guarda  
- ❌ No cerrar `dev.off()` → archivo corrupto  
- ❌ No cargar librerías (`ggplot2`, `dplyr`, `tidyr`)  
- ❌ Nombres de columnas incorrectos  

---

# 🧠 Conceptos clave

- **Formato wide vs long** → importante para ggplot  
- **Reproducibilidad** → scripts + funciones  
- **Automatización** → uso de SLURM  
- **Visualización** → clave para interpretación biológica  

---

# 🎯 Flujo completo del análisis

1. Limpieza de datos (funciones en R)  
2. Generación o carga de datos  
3. Análisis  
4. Visualización (ggplot2)  
5. Exportación (PDF)  
6. Ejecución en cluster (SLURM)  
7. Descarga de resultados  

---
