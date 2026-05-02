# Guía de Análisis de Genética de Poblaciones: PCA y Admixture

### Paso 1: Filtrado de SNPs con STACKS
Se utiliza el módulo `populations` para filtrar los datos y exportarlos en formatos compatibles con PLINK y VCF.

```bash
module load stacks
mkdir populationplink

populations -P input_data -O populationplink -M map_population.txt -t 4 -p 2 -r 0.8 --min-mac 2 --max-obs-het 0.5 --write-random-snp --plink --vcf
```

### Paso 2: Cálculo del PCA con PLINK
Cálculo de componentes principales a partir de los archivos generados.

```bash
module load plink/1.90
plink --file populations.plink --pca --recode 12 --allow-extra-chr
```
*Se obtienen los archivos `plink.eigenval` y `plink.eigenvec` para su posterior análisis en R.*

### Paso 3: Carga de R y entorno
```bash
module load R/4.4.2  # Carga la versión específica de R
R                    # Inicia la consola de R
```

### Paso 4: Librerías necesarias en R
```r
library(dplyr)    # Para manipulación de datos
library(ggplot2)  # Para visualización (gráficas)
library(readr)    # Para leer archivos de texto de forma eficiente
```

### Paso 5: Lectura de archivos del PCA
```r
pca <- read_table("plink.eigenvec", col_names = FALSE)
# Explicación: Lee los resultados del PCA. col_names = FALSE asigna nombres genéricos (X1, X2...).

eigenval <- scan("plink.eigenval")
# Explicación: Lee los valores propios (eigenvalues) que indican la variación explicada por cada componente.
```

### Paso 6: Renombrar columnas
```r
names(pca)[1] <- "Species"
names(pca)[2] <- "Ind"
names(pca)[3:ncol(pca)] <- paste0("PC", 1:(ncol(pca)-2))
# Explicación: Asigna nombres claros: Especie/Población, Individuo y PCs numerados.
```

### Paso 7: Cálculo del porcentaje de varianza explicada (PVE)
```r
pve <- data.frame(PC = 1:length(eigenval), pve = eigenval/sum(eigenval)*100)
# Fórmula: eigenval / sum(eigenval) * 100
```

### Paso 8: Generación de gráficos del PCA
```r
pdf("PCA.pdf")

# Gráfico de barras de varianza
a <- ggplot(pve, aes(PC, pve)) +
	geom_bar(stat = "identity") +
	ylab("Porcentaje de la variancia") +
	theme_light()
print(a)

# Gráfico del PCA (PC1 vs PC2)
b <- ggplot(pca, aes(PC1, PC2, col = Species)) +
	geom_point(size = 3) +
	scale_colour_manual(values = c("red", "blue")) +
	coord_equal() +
	theme_light() +
	xlab(paste0("PC1 (", signif(pve$pve[1], 3), "%)")) +
	ylab(paste0("PC2 (", signif(pve$pve[2], 3), "%)"))
print(b)

dev.off()
```
*Interpretación: Permite reconocer poblaciones diferenciadas. Individuos de Trianatus suelen mostrar mayor variabilidad (Pi) y heterocigosidad comparados con Alopecuroides.*

### Paso 9: Técnicas de ordenamiento genético

1.  **PCA (Análisis de Componentes Principales):** Transforma variables correlacionadas en componentes no correlacionados. Reduce la dimensionalidad minimizando la pérdida de información. Ideal para datos numéricos y búsqueda de clusters.
2.  **PCoA (Análisis de Coordenadas Principales):** También llamado MDS métrico. Organiza muestras basándose en matrices de distancia (como Bray-Curtis). Es más flexible que el PCA al no limitarse a la distancia euclidiana.
3.  **DAPC (Análisis Discriminante de Componentes Principales):** Maximiza las diferencias entre grupos predefinidos. Útil para identificar estructura poblacional clara eliminando la variación interna del grupo.
4.  **NMDS (Escalamiento Multidimensional No Métrico):** Preserva el orden de rango de las disimilitudes. Es robusto para datos ecológicos complejos y no lineales; requiere revisar el valor de "estrés" para validar la ordenación.

### Paso 10: Gráficos de estructura con ADMIXTURE
Este paso permite reconocer la ancestría compartida entre individuos a partir del valor K (número de poblaciones).
### Paso 10: Gráficos de estructura con ADMIXTURE
Este análisis permite reconocer la ancestría compartida. El valor de **K** (número de poblaciones) es indicado por los mismos datos a partir de los cálculos de Admixture.

### Paso 11: Ejecutar Admixture para diferentes valores de K
Se corre un bucle para evaluar diferentes escenarios de agrupación (K=1 a K=5).

```bash
module load admixture

# Bucle para ejecutar K1 a K5 con validación cruzada (CV)
for K in 1 2 3 4 5; do 
  admixture --cv=10 plink.ped $K | tee log${K}.out
done
```

**Comando general:**
`admixture --cv=10 unlinked.bed <valor de K> | tee log<valor de K>.out`

---

### Paso 12: Evaluar el mejor K en R
Leemos los archivos `.out` generados para identificar qué valor de K tiene el menor error de validación.

```r
# Listar archivos de salida
f <- list.files(path = ".", pattern = ".out")

# Crear dataframe para almacenar resultados
lh_K <- data.frame(K = numeric(), CV_error = numeric())

# Extraer K y CV error usando expresiones regulares
for(i in f) {
  temp <- readLines(i)[grep("CV", readLines(i))]
  k <- as.integer(sub(".*?K=*?(\\d+).*", "\\1", temp))
  cv <- as.numeric(sub(".*?): *?(\\d+(?:.\\d+)).*", "\\1", temp))
  lh_K[nrow(lh_K) + 1,] <- c(k, cv)
}
```
*Explicación: El script busca la línea que contiene "CV", extrae el número de K y el valor de error asociado para cada archivo log.*

---

### Paso 13: Graficar el error de validación cruzada
```r
pdf("admixture.pdf")

ggplot(lh_K, aes(x = K, y = CV_error)) +
  geom_point() +
  geom_line() +
  ylab("Cross-validation error") +
  xlab("K") +
  theme_light()

dev.off()
```
*Interpretación: El valor de K con el **menor error** es el más adecuado para la estimación. En este caso, el mejor es **K = 2**.*

---

### Paso 14: Graficar la ancestralidad estimada (K=2)
Visualización de la proporción de ancestría para cada individuo.

```r
q <- read.table("plink.2.Q")

pdf("ancestralidad_Structure.pdf")
barplot(t(as.matrix(q)), 
        col = c("#ef8a62", "#91bfdb"), 
        xlab = "Individual #", 
        ylab = "Ancestry")
dev.off()
```

---

### Paso 15: Interpretación de resultados
*   **Ancestría:** Cada barra es un individuo y cada color una población. En estos datos de docencia, es raro pero notorio que **no se comparte ancestría** entre poblaciones.
*   **Especiación:** Los resultados sugieren un proceso de **especiación alopátrica** (separación física por cordilleras). El aislamiento ha sido tan prolongado que los estadísticos y los gráficos (PCA y Admixture) muestran poblaciones totalmente diferenciadas sin flujo génico actual.
*   **Variación:** Existe variación interna entre individuos, siendo especialmente marcada en la población *Alopecuroides*.

---

### Resumen de archivos generados


| Herramienta | Archivos Clave | Descripción |
| :--- | :--- | :--- |
| **PLINK / PCA** | `plink.eigenval`, `plink.eigenvec`, `PCA.pdf` | Valores propios, coordenadas y gráficas del PCA. |
| **Admixture** | `plink.K.Q`, `logK.out`, `admixture.pdf`, `ancestralidad_Structure.pdf` | Matrices de ancestría, logs de error y gráficas de estructura. |
| **Stacks** | `populations.snps.vcf`, `populations.sumstats.tsv`, `populations.log` | Variantes filtradas, estadísticas poblacionales y registros. |

---

**Nota sobre técnicas de ordenación:** 
Existen diversas técnicas según la naturaleza de los datos. El **PCA** se basa en secuencias (VCF) para reducir dimensionalidad y capturar la mayor varianza. El **PCoA** utiliza matrices de distancia ($F_{ST}$) permitiendo métricas flexibles. El **DAPC** maximiza diferencias entre grupos predefinidos tras un PCA. El **NMDS** es un método no métrico que preserva el rango de disimilitudes, ideal para relaciones ecológicas no lineales.
