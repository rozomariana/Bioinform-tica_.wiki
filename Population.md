# ANÁLISIS COMPLETO DE GENÉTICA DE POBLACIONES: DESDE STACKS HASTA ADMIXTURE
# ========================================================================
# Autora: Mariana Rozo R.
# Curso: Genómica
# Fecha: Abril 2026

# ========================================================================
# PARTE 1: PREPROCESAMIENTO DE DATOS CRUDOS CON STACKS
# ========================================================================
# Explicación: ts v2bam convierte archivos de tags a formato BAM
# Entrada: input_data/ con archivos de Stacks
# Salida: Archivos BAM para gstacks

#!/bin/bash
#SBATCH -p dev
#SBATCH -N 1
#SBATCH -n 4
#SBATCH -t 0-00:30
#SBATCH -o salida.out
#SBATCH -e error.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load stacks
tsv2bam -P ./input_data -M map_population.txt -t 4

# ========================================================================
# Explicación: gstacks ensambla loci, alinea reads y genotipifica individuos
# Entrada: Archivos BAM del paso anterior
# Salida: Archivos .calls, .alleles, .haplotypes en input_data/

#!/bin/bash
#SBATCH -p dev
#SBATCH -N 1
#SBATCH -n 4
#SBATCH -t 0-00:30
#SBATCH -o salida1.out
#SBATCH -e error1.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

gstacks -P ./input_data/ -M map_population.txt -t 4

# ========================================================================
# PARTE 2: ANÁLISIS DE POBLACIONES CON POPULATIONS
# ========================================================================
# Explicación: populations calcula estadísticas genético-poblacionales
# Parámetros clave:
#   -p 2: locus debe estar en al menos 2 poblaciones
#   -r 0.8: 80% de individuos por población deben tener el locus
#   --min-mac 2: alelo menor debe aparecer en al menos 2 individuos
#   --max-obs-het 0.5: máxima heterocigosidad observada = 50%
#   --fstats: calcula FIS, FST, FIT
#   --vcf: genera archivo VCF
# Salida: result/ con sumstats, VCF, archivos PLINK


mkdir result
populations -P input_data -O result -M map_population.txt -t 4 -p 2 -r 0.8 --min-mac 2 --max-obs-het 0.5 --write-random-snp --fstats --vcf

# ========================================================================
# PARTE 3: CÁLCULO DEL PCA CON PLINK
# ========================================================================
# Explicación: PLINK calcula componentes principales a partir de SNPs
# Entrada: populations.plink.ped y populations.plink.map
# Salida: plink.eigenval (valores propios) y plink.eigenvec (coordenadas)

module load plink/1.90
plink --file populations.plink --pca --recode 12 --allow-extra-chr

# ========================================================================
# PARTE 4: VISUALIZACIÓN DEL PCA EN R
# ========================================================================
# Explicación: Cargamos resultados del PCA y generamos gráficos
# Librerías necesarias: dplyr, ggplot2, readr

# Cargar librerías
library(dplyr)
library(ggplot2)
library(readr)

# Leer archivos del PCA
pca <- read_table("plink.eigenvec", col_names = FALSE)
eigenval <- scan("plink.eigenval")

# Renombrar columnas
names(pca)[1] <- "Species"
names(pca)[2] <- "Ind"
names(pca)[3:ncol(pca)] <- paste0("PC", 1:(ncol(pca)-2))

# Calcular porcentaje de varianza explicada
pve <- data.frame(PC = 1:length(eigenval), pve = eigenval/sum(eigenval)*100)

# Generar gráficos
pdf("PCA.pdf")

# Gráfico 1: Varianza explicada por cada componente principal
a <- ggplot(pve, aes(PC, pve)) +
    geom_bar(stat = "identity", fill = "steelblue") +
    ylab("Porcentaje de la varianza") +
    xlab("Componente Principal") +
    ggtitle("Varianza explicada por componente") +
    theme_light()
print(a)

# Gráfico 2: PC1 vs PC2 coloreado por especie
b <- ggplot(pca, aes(PC1, PC2, col = Species)) +
    geom_point(size = 3) +
    scale_colour_manual(values = c("red", "blue")) +
    coord_equal() +
    theme_light() +
    xlab(paste0("PC1 (", signif(pve$pve[1], 3), "%)")) +
    ylab(paste0("PC2 (", signif(pve$pve[2], 3), "%)")) +
    ggtitle("PCA de individuos")
print(b)

dev.off()

# Mostrar resumen
cat("PCA completado. Gráficos guardados en PCA.pdf\n")
print(pve[1:2,])

# ========================================================================
# PARTE 5: ANÁLISIS DE ESTRUCTURA POBLACIONAL CON ADMIXTURE
# ========================================================================
# Explicación: Admixture estima ancestría para diferentes K
# --cv=10: validación cruzada de 10 folds
# Probamos K desde 1 hasta 5 para encontrar el mejor número de poblaciones




module load admixture

for K in 1 2 3 4 5; do 
    admixture --cv=10 plink.ped $K | tee log${K}.out
done

echo "Admixture completado. Archivos generados: plink.1.Q a plink.5.Q"

# ========================================================================
# PARTE 6: EVALUACIÓN DEL MEJOR K Y GRAFICACIÓN EN R
# ========================================================================
# Explicación: Extraemos el error de validación cruzada de cada K
# El mejor K es el que tiene menor error


# Listar archivos de log
f <- list.files(path = ".", pattern = ".out")

# Crear data frame para almacenar resultados
lh_K <- data.frame(K = numeric(),
                   CV_error = numeric())

# Extraer K y CV error usando expresiones regulares
for(i in f) {
  temp <- readLines(i)[grep("CV", readLines(i))]
  k <- as.integer(sub(".*?K=*?(\\d+).*", "\\1", temp))
  cv <- as.numeric(sub(".*?): *?(\\d+(?:.\.\\d+)).*", "\\1", temp))
  lh_K[nrow(lh_K) + 1,] <- c(k, cv)
}

# Ordenar por K
lh_K <- lh_K[order(lh_K$K),]

# Graficar error de validación cruzada
pdf("admixture_CV_error.pdf")

ggplot(lh_K, aes(x = K, y = CV_error)) +
    geom_point(size = 3, color = "darkred") +
    geom_line(color = "darkred", size = 1) +
    ylab("Error de validación cruzada") +
    xlab("Número de poblaciones ancestrales (K)") +
    ggtitle("Selección del mejor K en Admixture") +
    theme_light()

dev.off()

# Mostrar resultados
cat("\n=== Resultados de validación cruzada ===\n")
print(lh_K)
cat("\nEl mejor K es:", lh_K$K[which.min(lh_K$CV_error)], "\n")


# ========================================================================
# PARTE 7: GRAFICAR ANCESTRÍA PARA EL MEJOR K
# ========================================================================
# Explicación: Para K=2 (mejor según CV error) graficamos ancestría
# Cada barra es un individuo, cada color una población ancestral


# Leer matriz de ancestría para K=2
q <- read.table("plink.2.Q")

# Graficar barras apiladas
pdf("ancestralidad_Structure.pdf")

barplot(t(as.matrix(q)), 
        col = c("#ef8a62", "#91bfdb"),
        xlab = "Individuo",
        ylab = "Proporción de ancestría",
        main = "Estructura poblacional (K=2)",
        border = NA,
        space = 0.1)

legend("topright",
       legend = c("Población 1", "Población 2"),
       fill = c("#ef8a62", "#91bfdb"),
       cex = 0.8)

dev.off()

cat("Gráfico de ancestría guardado en ancestralidad_Structure.pdf\n")


# Ver el archivo de resumen
echo "=== ESTADÍSTICAS POBLACIONALES ==="
cat populations.sumstats_summary.tsv


# Cargar y visualizar estadísticas en R
sumstats <- read.table("populations.sumstats_summary.tsv", header = TRUE)
print(sumstats)

# Calcular FST promedio entre poblaciones (si hay más de 2)
if(nrow(sumstats) > 2) {
  cat("\n=== FST por pares de poblaciones ===\n")
  # Nota: populations genera un archivo separado para FST por pares
  if(file.exists("populations.fst_summary.tsv")) {
    fst_pairs <- read.table("populations.fst_summary.tsv", header = TRUE)
    print(fst_pairs)
  }
}

# ========================================================================
# PARTE 9: RESUMEN DE ARCHIVOS GENERADOS
# ========================================================================

echo "=== ARCHIVOS GENERADOS ==="
echo ""
echo "Archivos de Stacks/populations:"
echo "  - populations.sumstats.tsv              # Estadísticas por locus"
echo "  - populations.sumstats_summary.tsv      # RESUMEN DE ESTADÍSTICAS"
echo "  - populations.hapstats.tsv              # Estadísticas de haplotipos"
echo "  - populations.snps.vcf                  # SNPs en formato VCF"
echo "  - populations.plink.ped                 # PLINK pedigree"
echo "  - populations.plink.map                 # PLINK map"
echo ""
echo "Archivos de PCA (PLINK + R):"
echo "  - plink.eigenval                        # Valores propios"
echo "  - plink.eigenvec                        # Coordenadas de individuos"
echo "  - PCA.pdf                               # Gráficos del PCA"
echo ""
echo "Archivos de Admixture:"
echo "  - plink.1.Q a plink.5.Q                 # Matrices de ancestría"
echo "  - log1.out a log5.out                   # Logs con CV error"
echo "  - admixture_CV_error.pdf                # Gráfico de selección de K"
echo "  - ancestralidad_Structure.pdf           # Gráfico de ancestría para K=2"


# ========================================================================
# PARTE 10: INTERPRETACIÓN DE RESULTADOS
# ========================================================================
# 
# Según los resultados obtenidos en clase:
#
# 1. DIVERSIDAD GENÉTICA:
#    - Trianatus: Mayor diversidad (π alto ~0.47, Ho ~0.45)
#    - Alopecuroides: Menor diversidad (π bajo ~0.28, Ho ~0.25)
#
# 2. ENDOGAMIA (FIS):
#    - Trianatus: FIS negativo (~-0.02) → exceso de heterocigotos
#    - Alopecuroides: FIS positivo (~0.05) → cierto nivel de endogamia
#
# 3. DIFERENCIACIÓN (FST):
#    - FST alto entre especies → poblaciones bien diferenciadas
#
# 4. PCA:
#    - Dos clusters claramente separados (uno por especie)
#    - PC1 explica la mayor parte de la varianza
#
# 5. ADMIXTURE:
#    - Mejor K = 2 (menor error de validación cruzada)
#    - Ancestría pura: cada individuo pertenece 100% a una población
#    - No hay evidencia de ancestría compartida
#
# 6. CONTEXTO BIOLÓGICO:
#    - Especiación alopátrica (separadas por cordilleras)
#    - Tiempo suficiente para diferenciación genética completa
#    - Sin flujo génico actual entre poblaciones
#
# ========================================================================
# ========================================================================
# PARTE 11: EXPLICACIÓN DE LOS PROGRAMAS UTILIZADOS
# ========================================================================
#
# 1. tsv2bam (Stacks):
#    Convierte archivos de tags a formato BAM (binario de alineamientos)
#
# 2. gstacks (Stacks):
#    Ensambla loci, alinea reads y genotipifica individuos
#
# 3. populations (Stacks):
#    Calcula estadísticas poblacionales (FIS, FST, π, heterocigosidad)
#    Filtra SNPs según criterios de calidad
#
# 4. PLINK:
#    Calcula PCA para visualizar relaciones entre individuos
#    Reduce dimensionalidad de datos genéticos
#
# 5. Admixture:
#    Estima ancestría y estructura poblacional
#    Identifica el número óptimo de poblaciones (K)
#
# 6. R + ggplot2:
#    Visualización de resultados PCA y Admixture
#
# ========================================================================

# ========================================================================
# FIN DEL ANÁLISIS
# ========================================================================
# Para ejecutar todo el flujo paso a paso:
# 1. Guardar los scripts .sh y ejecutarlos con sbatch
# 2. Ejecutar los comandos de R en una sesión de R o como script
# 3. Revisar los archivos PDF generados para interpretar resultados
# ========================================================================



