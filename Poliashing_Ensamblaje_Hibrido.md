<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Pipeline de Polishing Genómico con Pilon</h1>
<blockquote>
<p>Corrección de errores en ensamblajes usando lecturas Illumina paired-end</p>
</blockquote>
<hr>
<h2>1. Indexación del Genoma</h2>
<p>Prepara el genoma ensamblado para alineamiento rápido con BWA.</p>
<pre><code class="language-bash">#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 0-00:20
#SBATCH -o salida.out
#SBATCH -e error.err

module load bwa
bwa index assembly.fasta
</code></pre>

Parámetro | Descripción
-- | --
assembly.fasta | Ensamblaje borrador (input)


<hr>
<h2>Interpretación y Estrategia de Iteraciones</h2>
<pre><code>Antes del polishing          Después del polishing
─────────────────────        ─────────────────────
↑ Errores por 100 kb    →    ↓ Errores por 100 kb  ✓
↓ Precisión             →    ↑ Precisión            ✓
N50 = X                 →    N50 ≈ X  (puede o no cambiar)
</code></pre>
<p><strong>Recomendación:</strong> Correr Pilon <strong>2–3 veces</strong> de forma iterativa, usando el output de cada ronda como input de la siguiente. Detener cuando QUAST deje de mostrar mejoras entre iteraciones.</p>
<blockquote>
<p>⚠️ <strong>Nota importante:</strong> El polishing mejora la <strong>precisión de bases</strong>, pero <strong>no modifica la estructura</strong> del ensamblaje (número de contigs, N50). Para mejorar la contiguidad se requieren otros enfoques (e.g., scaffolding con lecturas largas).</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>