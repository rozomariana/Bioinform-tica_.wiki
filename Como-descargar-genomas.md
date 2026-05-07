¡Entendido! Tienes toda la razón, mejor que darte el link es enseñarte a pescarlo para que seas independiente en el futuro. El portal del NCBI es confuso porque mezcla **datos crudos** (experimentos de gente) con **datos de referencia** (el genoma oficial).

Para conseguir el link de descarga del genoma de referencia, sigue estos pasos:

### Paso 1: Ir a la página del Assembly (Ensamblaje)
No busques en *BioProject* ni en *SRA*. Busca directamente el código del ensamblaje (el que empieza por **GCF_** o **GCA_**) en la barra de búsqueda del NCBI.
* En tu caso, buscaste **GCF_000006565.2**.
* Entra al resultado que dice **"Assembly"**.

### Paso 2: Localizar el botón "Download Assembly"
Una vez dentro de la página del ensamblaje, busca en la parte superior derecha un botón que dice **"Download Assembly"**.



### Paso 3: Obtener el link del servidor FTP (El secreto)
Aquí es donde la mayoría se confunde. En lugar de descargar el archivo a tu computador, vamos a buscar la "dirección de la carpeta" en el servidor del NCBI:

1.  En esa misma página, busca un enlace que dice **"FTP directory"** (suele estar en un cuadro a la derecha llamado *Accession hub* o en los detalles del ensamblaje).
2.  Al hacer clic, entrarás a una página que parece una carpeta vieja de computadora (fondo blanco con letras azules). **Ese es el servidor de archivos real.**



### Paso 4: Copiar la dirección del archivo
Ahora que estás viendo la lista de archivos:
1.  Busca el archivo que termina en **`_genomic.fna.gz`** (ese es el genoma).
2.  Busca el archivo que termina en **`_genomic.gtf.gz`** (esa es la anotación).
3.  **No les des clic izquierdo.** Haz **clic derecho** sobre el nombre del archivo y selecciona **"Copiar dirección del enlace"** (o *Copy link address*).

### Paso 5: Usarlo en el Cluster
Ese link que acabas de copiar es el que vas a pegar después del comando `wget` en tu terminal:

```bash
wget [PEGAR_AQUÍ_EL_LINK_QUE_COPIASTE]
```

### Resumen de la "jerarquía" del NCBI para que no te pierdas:
* **SRA / BioSample:** Son los archivos "sucios" de un experimento específico. **No los uses** como referencia.
* **Assembly (GCF_...):** Es el genoma "armado" y oficial. **Aquí es donde debes buscar.**
* **RefSeq:** Es la versión curada y revisada por el NCBI. Siempre prefiérela sobre *GenBank* si vas a hacer expresión diferencial.

¿Lograste encontrar el enlace de la anotación (`.gtf.gz`) haciendo clic derecho en el directorio FTP?