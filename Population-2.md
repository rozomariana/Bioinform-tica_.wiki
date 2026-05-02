# Análisis de PCA y Estructura Poblacional con Stacks, PLINK, Admixture y R

## PCA

```bash
# =================================================================
# PASO 1: FILTRADO DE SNPs CON STACKS
# =================================================================

module load stacks
mkdir populationplink

populations -P input_data -O populationplink -M map_population.txt -t 4 -p 2 -r 0.8 --min-mac 2 --max-obs-het 0.5 --write-random-snp --plink --vcf

# =================================================================
# PASO 2: CÁLCULO DEL PCA CON PLINK
# =================================================================
# Usando las carpetas pli.mao y plik.ped:

module load plink/1.90
plink --file populations.plink --pca --recode 12 --allow-extra-chr

# Se obtienen: Archivos plink.eigenval y plink.eigenvec, vamos a cargarlos en R

# =================================================================
# PASO 3: CARGAR R PARA VISUALIZACIÓN
# =================================================================

# Usaremos los archivos para R
module avail R
module load R/4.4.2  # Carga la versión específica de R
R --version         # Verifica la versión cargada

R

# =================================================================
# PASO 4: LIBRERÍAS NECESARIAS EN R
# =================================================================

library(dplyr)
library(ggplot2)
library(readr)

# Explicación: 
# dplyr: para manipulación de datos.
# ggplot2: para visualización (gráficas).
# readr: para leer archivos de texto de forma eficiente.

# =================================================================
# PASO 4: LIBRERÍAS NECESARIAS EN R
# =================================================================

library(dplyr)
library(ggplot2)
library(readr)

# Explicación: 
# dplyr: para manipulación de datos.
# ggplot2: para visualización (gráficas).
# readr: para leer archivos de texto de forma eficiente.

# =================================================================
# PASO 5: LEER ARCHIVOS DEL PCA
# =================================================================

pca <- read_table("plink.eigenvec", col_names = FALSE)

# Explicación: Lee el archivo plink.eigenvec, que contiene los resultados del PCA.
# col_names = FALSE indica que el archivo no tiene nombres de columnas, 
# así que R asigna nombres genéricos (X1, X2, etc.).

eigenval <- scan("plink.eigenval")

# Exp: Lee el archivo plink.eigenval, que contiene los valores propios (eigenvalues) del PCA.
# Estos valores indican cuánta variación explica cada componente principal.

# =================================================================
# PASO 6: RENOMBRAR COLUMNAS DEL DATA FRAME
# =================================================================

names(pca)[1] <- "Species"
names(pca)[2] <- "Ind"
names(pca)[3:ncol(pca)] <- paste0("PC", 1:(ncol(pca)-2))

# Exp: Aquí se asignan nombres más claros a las columnas:
# Columna 1 → "Species" (probablemente población o grupo).
# Columna 2 → "Ind" (identificador individual).
# Columnas 3 en adelante → "PC1", "PC2", "PC3", etc.
# paste0("PC", 1:(ncol(pca)-2)) genera nombres dinámicamente según el número de columnas.

# =================================================================
# PASO 7: CALCULAR PORCENTAJE DE VARIANZA EXPLICADA
# =================================================================

pve <- data.frame(PC = 1:length(eigenval), pve = eigenval/sum(eigenval)*100)

# Crea un data frame con:
# PC: número de componente principal (1, 2, 3, ...)
# pve: porcentaje de varianza explicada por cada componente
# La fórmula: eigenval / sum(eigenval) * 100 (convierte los eigenvalores en porcentajes.)

# =================================================================
# PASO 8: GENERAR GRÁFICOS DEL PCA
# =================================================================

# Graficos informativos de componentes principales y PCA final
pdf("PCA.pdf")

a <- ggplot(pve, aes(PC, pve)) +
	geom_bar(stat = "identity") +
	ylab("Percentage de la variancia") +
	theme_light()
print(a)

# Explicacion: ilustra la varianza genetica para cada componente principal y se reconoce 
# los valores de porcentaje de varianza calculados para los dos primeros componentes 
# principales que son los que suelen ser usados.

b <- ggplot(pca, aes(PC1, PC2, col = Species)) +
	geom_point(size = 3) +
	scale_colour_manual(values = c("red", "blue")) +
	coord_equal() +
	theme_light() +
	xlab(paste0("PC1 (", signif(pve$pve[1], 3), "%)")) +
	ylab(paste0("PC2 (", signif(pve$pve[2], 3), "%)"))
print(b)

dev.off()

# Explicación: Trianatus tiene mucha variabilidad entre individuos de la misma especie, 
# es decir valor pi es mayor y con mayor heterocigosidad, y los alopecuroides posiblemente 
# debe ser mas bajos esos parámetros. Por otro lado el FST te concuerda con el grafico ya 
# que son poblaciones bien diferenciadas.
# Los valores pi debe ser mas alto en individuos de Trianatus que la poblacion Alopecuroides.
# Utilizando la tabla population summary stats summary.

# =================================================================
# PASO 9: TÉCNICAS DE ORDENAMIENTO GENÉTICO
# =================================================================

# EXISTEN: PCA, PCoA, DAPC, NMDS

## 1. PCA (Principal Component Analysis - Análisis de Componentes Principales)

El PCA es una técnica estadística que transforma un conjunto de variables originales, 
posiblemente correlacionadas, en un nuevo conjunto de variables no correlacionadas 
llamadas componentes principales (CP). Su objetivo principal es la reducción de la 
dimensionalidad: busca proyectar datos de alta dimensión en un espacio de dos o tres 
dimensiones (un plano o cubo) que capture la mayor cantidad de varianza posible, 
minimizando la pérdida de información. La primera componente (CP1) explica la mayor 
varianza, la segunda (CP2) la siguiente mayor varianza y así sucesivamente. Es ideal 
para datos numéricos donde se busca identificar patrones, agrupamientos (clusters) o 
variables influyentes.

## 2. PCoA (Principal Coordinate Analysis - Análisis de Coordenadas Principales)

El PCoA, también conocido como escalamiento métrico multidimensional (MDS), es una 
técnica que organiza los objetos (muestras) en un espacio de baja dimensión basándose 
en una matriz de distancias o disimilitud. A diferencia del PCA, que se basa únicamente 
en distancias euclidianas, el PCoA es más flexible y permite utilizar métricas de 
distancia complejas o ecológicas (como Bray-Curtis o UniFrac), lo que lo hace muy 
popular en estudios de microbioma y ecología comunitaria. El objetivo es maximizar la 
diferencia entre muestras reflejando fielmente la estructura de distancias de los 
datos originales en los ejes principales.

## 3. DAPC (Discriminant Analysis of Principal Components - Análisis Discriminante de Componentes Principales)

El DAPC es una técnica diseñada específicamente para identificar y maximizar las 
diferencias entre grupos predefinidos de individuos. Primero, utiliza PCA para 
transformar los datos y reducir la dimensionalidad (eliminando la variación interna 
del grupo), y posteriormente aplica un Análisis Discriminante (DA) sobre esos 
componentes principales. Esto permite una visualización muy clara de los clusters y 
es extremadamente útil en genética de poblaciones para identificar la estructura 
poblacional, especialmente cuando se busca maximizar la separación entre grupos y no 
la varianza total de los datos.

## 4. NMDS (Non-metric Multidimensional Scaling - Escalamiento Multidimensional No Métrico)

El NMDS es un método de ordenación no métrico que preserva el orden de rango de las 
disimilitudes (la posición relativa) entre muestras en lugar de los valores exactos 
de distancia. A diferencia del PCA o PCoA, el NMDS es un proceso iterativo que intenta 
organizar los puntos en un mapa 2D o 3D de manera que las distancias en el mapa reflejen 
la clasificación de las distancias biológicas originales. Es considerado una de las 
técnicas más robustas para datos ecológicos complejos o ruidosos que no son lineales, 
aunque requiere comprobar el valor de "estrés" para asegurar que la ordenación es confiable.

# =================================================================
# PASO 10: GRÁFICOS DE ESTRUCTURA CON ADMIXTURE
# =================================================================

# Permite reconocer ancestria compartida
# El valor K me lo indican los mismos datos, entonces me indica el numero de poblaciones 
# a partir de lo que calcula admixture

# =================================================================
# PASO 11: EJECUTAR ADMIXTURE PARA DIFERENTES VALORES DE K
# =================================================================

module load admixture

for K in 1 2 3 4 5; do admixture --cv=10 plink.ped $K | tee log${K}.out; done

# Se obtiene:
# (base) [bio.pt@caldas01 populationplink]$ ls
# PCAa.pdf  log3.out   plink.1.Q  plink.3.Q  plink.5.Q       plink.map                   populations.hapstats.tsv  populations.plink.ped
# PCAb.pdf  log4.out   plink.2.P  plink.4.P  plink.eigenval  plink.nosex                 populations.log           populations.snps.vcf
# log1.out  log5.out   plink.2.Q  plink.4.Q  plink.eigenvec  plink.ped                   populations.log.distribs  populations.sumstats.tsv
# log2.out  plink.1.P  plink.3.P  plink.5.P  plink.log       populations.haplotypes.tsv  populations.plink.map     populations.sumstats_summary.tsv

# Comando general de admixture:
# admixture --cv=10 unlinked.bed <valor de K> | tee log<valor de K>.out

# =================================================================
# PASO 12: EVALUAR EL MEJOR K EN R
# =================================================================

f <- list.files(path = ".", pattern = ".out")

# Exp: Para revisar los archivos .out y lo coloco en una lista en la ruta donde estoy, path = "."

lh_K <- data.frame(K = numeric(),
                   CV_error = numeric())

# Usando expresiones regulares 
for(i in f) {
  temp <- readLines(i)[grep("CV", readLines(i))]
  k <- as.integer(sub(".*?K=*?(\\d+).*", "\\1", temp))
  cv <- as.numeric(sub(".*?): *?(\\d+(?:.\\d+)).*", "\\1", temp))
  lh_K[nrow(lh_K) + 1,] <- c(k, cv)
}

# Exp: lee el archivo hasta donde diga CV, haz un grep "CV" dentro de log1.out...
# Dentro de la variable K convierte en numero y déjeme solo el valor de K
# En la otra variable cv dame el valor de validación (error).
# =================================================================
# PASO 13: GRÁFICAR EL ERROR DE VALIDACIÓN CRUZADA
# =================================================================

# Hacer grafica y escoger el numero de K 

pdf("admixture.pdf")

a <- ggplot(lh_K, aes(x = K, y = CV_error)) +
  geom_point() +
  geom_line() +
  ylab("Cross-validation error") +
  xlab("K") +
  theme_light()
print(a)

dev.off()

library(ggplot2)

# Explicacion: el que tenga menor error es el mejor K para la estimación de las poblaciones, 
# en este caso el mejor es un K = 2

# =================================================================
# PASO 14: GRAFICAR LA ANCESTRALIDAD ESTIMADA POR ADMIXTURE
# =================================================================

### Graficar la ancestralidad estimada por admixture para cada individuo.
# Modifico k = 2

q <- read.table("plink.2.Q")

# plot
pdf("ancestralidad_Structure.pdf")
barplot(t(as.matrix(q)), col = c("#ef8a62", "#91bfdb"), xlab = "Individual #", ylab = "Ancestry")
dev.off()

# =================================================================
# PASO 15: INTERPRETACIÓN DE RESULTADOS
# =================================================================

# Al revisar la gráfica, cada barra corresponde a un individuo y cada color a cada poblacion. 
# No se comparte ancestria compartida entre poblaciones, es muy raro pero dado que son datos 
# de docencia permite es reconocer esto.

# Se reconoce proceso de especiación alopátrica separadas por las cordilleras, el proceso de 
# separación se dio hace mucho tiempo, ya hay un proceso de especiación marcado que en todos 
# los estadísticos se reconoce que son totalmente diferentes, por lo cual no se reconoce 
# ancestria compartida con el grafico de admixture y el pca, hay variación entre individuos, 
# es notoria para la poblacion Alopecuroides.

# =================================================================
# RESUMEN DE ARCHIVOS GENERADOS
# =================================================================

## Archivos de PLINK/PCA:
# - plink.eigenval      : Valores propios del PCA
# - plink.eigenvec      : Coordenadas de individuos en el PCA
# - PCA.pdf             : Gráficos del PCA (varianza explicada y PC1 vs PC2)

## Archivos de Admixture:
# - plink.1.Q, plink.2.Q, ... : Matrices de ancestría para cada K
# - log1.out, log2.out, ...   : Logs con errores de validación cruzada
# - admixture.pdf             : Gráfico de CV error vs K
# - ancestralidad_Structure.pdf : Gráfico de barras de ancestría para K=2

## Archivos de Stacks/populations:
# - populations.plink.ped, populations.plink.map : Archivos PLINK
# - populations.snps.vcf : Archivo VCF
# - populations.sumstats.tsv, populations.sumstats_summary.tsv : Estadísticas poblacionales
# - populations.hapstats.tsv, populations.haplotypes.tsv : Estadísticas de haplotipos
# - populations.log, populations.log.distribs : Logs de populations


Existen diversas técnicas de ordenación según la naturaleza de los datos. El PCA se basa exclusivamente en datos y secuencias (como archivos VCF) para reducir la dimensionalidad y capturar la mayor varianza posible. El PCoA, en cambio, trabaja a partir de matrices de distancia o disimilitud (como matrices de $F_{ST}$), permitiendo métricas más flexibles. Por su parte, el DAPC está diseñado para maximizar las diferencias entre grupos predefinidos mediante una transformación previa por PCA, siendo muy útil para identificar estructuras poblacionales. Finalmente, el NMDS es un método no métrico que preserva el orden de rango de las disimilitudes, siendo ideal para datos ecológicos complejos donde las relaciones no son lineales.