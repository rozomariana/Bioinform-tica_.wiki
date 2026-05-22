# Para identificar ADN de muestras ambientales...
(Generalmente se usa para identificar especies).

En humanos, lo más usado son muestras fecales.  
El ADN suele estar degradado porque son muestras difíciles.

- **Metabarcoding:**  
  A partir de un amplicón se obtienen muchos fragmentos de múltiples especies (solo una parte de la muestra, no el genoma completo).

- **Shotgun metagenomics:**  
  Los fragmentos se secuencian aleatoriamente y luego se intenta identificar a qué partes corresponden, reconstruyendo potencialmente genomas completos de las especies dentro de la muestra.

  Es posible reconstruir genomas completos individuales a partir del metagenoma, conocidos como **MAGs (Metagenome-Assembled Genomes)**, los cuales pueden proporcionar gran cantidad de información sobre las especies estudiadas.

  **Problema:** se necesita mucho ADN y mucho dinero.

---

# Clase: muestras de lugares con azufre y magnesio, baja cantidad de nutrientes
(Organismos que sobreviven a condiciones extremas).

El estudio metagenómico específico con el que trabajaremos fue realizado para analizar la respuesta de la comunidad bacteriana de Cuatro Ciénegas al enriquecimiento de nutrientes.

En [este trabajo](https://elifesciences.org/articles/49816#s4), los autores compararon las diferencias entre la comunidad microbiana en su ambiente natural oligotrófico y deficiente en fósforo, y esa misma comunidad sometida a un tratamiento de fertilización.

<img width="1365" height="676" alt="image" src="https://github.com/user-attachments/assets/8c301d7d-1647-4204-9c8c-13adebaa7e05" />

Las lecturas *forward* suelen tener menor calidad.

---

# Filtrado con Trimmomatic

## IMPORTANTE
Los archivos de salida deben terminar en `.fastq.gz`

```bash
module load java11

java -jar /opt/ohpc/pub/apps/trimmomatic/0.38/bin/trimmomatic-0.38.jar PE \
-phred33 \
JC1A_1.fastq JC1A_2.fastq \
R1_pairedJC1A.fastq.gz R1_unpaired.fastq.gz \
R2_pairedJC1A.fastq.gz R2_unpaired.fastq.gz \
ILLUMINACLIP:/opt/ohpc/pub/apps/trimmomatic/0.38/bin/adapters/TruSeq3-PE.fa:2:40:15 \
LEADING:3 TRAILING:3 \
SLIDINGWINDOW:4:20 \
MINLEN:35

java -jar /opt/ohpc/pub/apps/trimmomatic/0.38/bin/trimmomatic-0.38.jar PE \
-phred33 \
JP4D_1.fastq JP4D_2.fastq \
R1_pairedJP4D.fastq.gz R1_unpaired.fastq.gz \
R2_pairedJP4D.fastq.gz R2_unpaired.fastq.gz \
ILLUMINACLIP:/opt/ohpc/pub/apps/trimmomatic/0.38/bin/adapters/TruSeq3-PE.fa:2:40:15 \
LEADING:3 TRAILING:3 \
SLIDINGWINDOW:4:20 \
MINLEN:35
```

---

# Ensamblaje metagenómico

**MetaSPAdes** es un ensamblador *de novo* para datos NGS diseñado para ensamblar metagenomas grandes y complejos. Hace parte del paquete **SPAdes**, el cual contiene diferentes pipelines de ensamblaje.

## Problemas del ensamblaje metagenómico

- Diferencias en la cobertura entre genomas debido a variaciones de abundancia.
- Distintas especies pueden compartir regiones conservadas.
- Presencia de múltiples cepas de una misma especie dentro de la comunidad.

SPAdes ya maneja el problema de cobertura no uniforme dentro de su algoritmo, por lo que es útil para comunidades simples. Sin embargo, **metaSPAdes** también aborda los otros problemas, permitiendo ensamblar metagenomas provenientes de comunidades complejas.

---

# Script de ensamblaje con metaSPAdes

```bash
#!/bin/bash

#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 5:00:00
#SBATCH -o salida_ensamblajemetagenomica.out
#SBATCH -e error_ensamblajemetagenomica.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load spades

metaspades.py \
-1 R1_pairedJC1A.fastq.gz \
-2 R2_pairedJC1A.fastq.gz \
-o assembly_JC1A

metaspades.py \
-1 R1_pairedJP4D.fastq.gz \
-2 R2_pairedJP4D.fastq.gz \
-o assembly_JP4D
```

---

# Ensamblaje convencional y evaluación

```bash
spades.py --careful \
-1 R1_paired.fastq \
-2 R2_paired.fastq \
-o ecoli_illumina
```

```bash
/datacnmat01/ciencias/appsbio/conda/pkgs/quast-5.2.0-py39pl5321h4e691d4_3/opt/quast-5.2.0/quast.py \
scaffolds.fasta \
-o quast_results
```

---

# Creación de MAGs (Metagenome-Assembled Genomes)

Para **shotgun metagenomics** se deben crear MAGs, mientras que para **metabarcoding** no es obligatorio.

Se crea una carpeta dentro del ensamblaje y allí se colocan los archivos:

- `R1_paired.fastq.gz`
- `R2_paired.fastq.gz`

## Ejemplo con MaxBin

```bash
~/data/MaxBin-2.2.7/run_MaxBin.pl \
-thread 4 \
-contig contigs.fasta \
-reads R1_pairedJP4D.fastq.gz \
-reads2 R2_pairedJP4D.fastq.gz \
-out MAXBIN/JP4D
```

```bash
~/data/MaxBin-2.2.7/run_MaxBin.pl \
-thread 4 \
-contig contigs.fasta \
-reads R1_pairedJP4D.fastq.gz \
-reads2 R2_pairedJP4D.fastq.gz \
-out MAXBIN/JP4D
```

---

# Clasificación taxonómica y visualización

## Flujo general

1. Ensamblaje
2. Creación de MAGs
3. Clasificación taxonómica con Kraken
4. Visualización en Pavian

---

# Visualización en Pavian

En Pavian se puede visualizar:

- Cuántas lecturas pertenecen a cada grupo taxonómico.
- Qué porcentaje de toda la base fue clasificado.

Generalmente, en este tipo de muestras es más difícil clasificar las lecturas y suelen obtenerse porcentajes cercanos al **30%**.

Los MAGs generados luego reciben una asignación taxonómica individual.

En nuestro caso, solo trabajaremos con uno como ejercicio.
SE DESCARGA EL REPORT QUE ME SALGA Y EL DE LA DIRECCIÓN  LA RUTA ES E DATA REPORFILES 

```
# --- Procesamiento y Gráficos ---
merged_metagenomes <- import_biom("cuatroc.biom")
class(merged_metagenomes)
head(merged_metagenomes@tax_table@.Data)

# Limpieza de nombres de taxonomía y asignación de columnas
merged_metagenomes@tax_table@.Data <- substring(merged_metagenomes@tax_table@.Data, 4)
colnames(merged_metagenomes@tax_table@.Data)<- c("Kingdom", "Phylum", "Class", "Order", "Family", "Genus", "Species")

# Exploración rápida
unique(merged_metagenomes@tax_table@.Data[,"Phylum"])
sum(merged_metagenomes@tax_table@.Data[,"Phylum"] == "Firmicutes")
unique(merged_metagenomes@tax_table@.Data[merged_metagenomes@tax_table@.Data[,"Phylum"] == "Firmicutes", "Class"])

# Filtrado: Solo bacterias y géneros identificados
merged_metagenomes <- subset_taxa(merged_metagenomes, Kingdom == "Bacteria")
summary(merged_metagenomes@tax_table@.Data== "")
merged_metagenomes <- subset_taxa(merged_metagenomes, Genus != "")

# Transformación a abundancia relativa (%)
percentages <- transform_sample_counts(merged_metagenomes, function(x) x*100 / sum(x) )
percentages_glom <- tax_glom(percentages, taxrank = 'Phylum')
percentages_df <- psmelt(percentages_glom)

# Preparación para abundancia absoluta
absolute_glom <- tax_glom(physeq = merged_metagenomes, taxrank = "Phylum")
absolute_df <- psmelt(absolute_glom)

# --- Generación de PDFs y Plots ---

pdf("absolute_porcentaje_Phylum.pdf")

# Gráfico de Abundancia Absoluta
absolute_df$Phylum <- as.factor(absolute_df$Phylum)
phylum_colors_abs <- colorRampPalette(brewer.pal(8,"Dark2"))(length(levels(absolute_df$Phylum)))
absolute_plot <- ggplot(data= absolute_df, aes(x=Sample, y=Abundance, fill=Phylum)) +
      geom_bar(stat="identity", position="stack") +
      scale_fill_manual(values = phylum_colors_abs)
print(absolute_plot) 

# Gráfico de Abundancia Relativa
percentages_df$Phylum <- as.factor(percentages_df$Phylum)
phylum_colors_rel <- colorRampPalette(brewer.pal(8,"Dark2"))(length(levels(percentages_df$Phylum)))
relative_plot <- ggplot(data=percentages_df, aes(x=Sample, y=Abundance, fill=Phylum)) +
      geom_bar(stat="identity", position="stack") +
      scale_fill_manual(values = phylum_colors_rel)
print(relative_plot)
dev.off()

# --- Diagrama de Cuerdas (Circos Plot) ---

data_circos <- percentages_df %>%
  mutate(Phylum = as.character(Phylum)) %>% 
  group_by(Sample, Phylum) %>%
  summarise(Abundance = sum(Abundance), .groups = 'drop')

# Matriz de adyacencia
chord_matrix <- data_circos %>%
  pivot_wider(names_from = Phylum, values_from = Abundance, values_fill = 0) %>%
  column_to_rownames("Sample")
mat <- as.matrix(chord_matrix)

sample_names <- rownames(mat)
phyla_names <- colnames(mat)
all_entities <- c(sample_names, phyla_names)
n_entities <- length(all_entities)

# Paleta de colores manual
colores_muestras <- c(
  "JC1A" = "#de2d26", # Lago natural
  "JP41" = "#31a354", # Pozo no fertilizado (Control)
  "JP4D" = "#3182bd"  # Pozo fertilizado
)

colores_phyla <- turbo(length(phyla_names)) 
names(colores_phyla) <- phyla_names
grid.col <- colores_phyla

for(sample in names(colores_muestras)) {
    if(sample %in% all_entities) {
        grid.col[sample] <- colores_muestras[sample]
    }
}

circos.clear()
circos.par(gap.after = rep(1.5, n_entities))

pdf("circosplot.pdf")
chordDiagram(mat, 
             reduce = 0, 
             grid.col = grid.col, 
             transparency = 0.4, 
             directional = 1, 
             direction.type = c("diffHeight", "arrows"), 
             link.arr.type = "big.arrow",
             annotationTrack = "grid", 
             preAllocateTracks = list(track.height = 0.3)
             )

# Etiquetas y detalles finales
circos.track(track.index = 1, panel.fun = function(x, y) {
  circos.text(CELL_META$xcenter, CELL_META$ylim[1], CELL_META$sector.index, 
              facing = "clockwise", niceFacing = TRUE, adj = c(0, 0.5), 
              cex = 0.3)
}, bg.border = NA)

title("Distribución de Phyla por Muestra")
dev.off()
```
Análisis:

En este estudio se analizaron tres muestras principales: JC1A (lago natural), JP41 (pozo no fertilizado como control) y JP4D (pozo fertilizado). 

<img width="559" height="562" alt="image" src="https://github.com/user-attachments/assets/1c01a665-3e30-45eb-8086-a629a81326fe" />

Análisis: A través del gráfico de abundancias, se observó que el entorno con fertilizante (JP4D) presenta una mayor diversidad de filos y especies. Específicamente, las Acidobacterias muestran una mayor presencia en las cuencas naturales, mientras que en la muestra control predominan los Bacteroidetes. Se reconoce que la fertilización incrementó drásticamente la biomasa bacteriana total en JP4D. Esto es esperado dado que en un sistema oligotrófico, el principal factor limitante es el fósforo, al añadir nutrientes, se elimina esa limitación y las poblaciones bacterianas proliferan masivamente un fenómeno clásico de bloom microbiano inducido por eutrofización. En JC1A predomina Bacteroidetes, filo adaptado a ambientes con materia orgánica compleja y con eficiencia metabólica alta bajo condiciones de escasez. En JP4D se observa una mayor representación de Proteobacteria y Acidobacteria, filos típicamente asociados a ambientes con mayor disponibilidad de carbono y nutrientes. Ademas la dominancia de Bacteroidetes en el ambiente natural refleja una comunidad adaptada a reciclar materia orgánica recalcitrante con alta eficiencia energética rasgo adaptativo clave en ecosistemas deficientes en fósforo.

<img width="565" height="561" alt="image" src="https://github.com/user-attachments/assets/0285264f-7c9e-41bd-af7c-8df2922a8c7f" />

Análisis: La fertilización no solo aumentó la abundancia total (Figura 1), sino que restructuró la composición de la comunidad. Al añadir nutrientes, taxas que estaban en baja proporción pudieron competir, aumentando la diversidad aparente. Este cambio de composición es una señal de sucesión ecológica dirigida por nutrientes. En Cuatro Ciénegas, la comunidad natural está finamente ajustada a condiciones oligotróficas; la perturbación rompe ese equilibrio y favorece a organismos oportunistas de crecimiento rápido, lo que puede ser irreversible si la presión continúa.

<img width="676" height="564" alt="image" src="https://github.com/user-attachments/assets/c876e228-b532-49a8-bfe9-686d9aa77662" />

Análisis: El philo más dominante en el sistema es Proteobacteria domina el diagrama como el filo con mayor número e intensidad de conexiones, especialmente hacia JP4D el pozo fertilizado. Esto confirma que, tras la fertilización, Proteobacteria se convierte en el eje central de la red microbiana lo cual es biológicamente coherente porque este filo incluye muchos copiotrofos (organismos que responden rápidamente a pulsos de nutrientes). Las cuerdas hacia JC1A y JP41 son más delgadas y distribuidas entre más filos, reflejando una red más equilibrada y diversa en términos de interacciones característica de comunidades maduras en equilibrio oligotrófico. 

A modo de conclusión se reconoce que en estos ecosistemas, la red de interacciones microbianas es fundamental para los ciclos biogeoquímicos (especialmente el ciclo del fósforo y el azufre). La fertilización colapsa esa red hacia una dominancia de Proteobacteria, lo que implica una simplificación funcional del ecosistema menos redundancia y mayor vulnerabilidad ante perturbaciones futuras.