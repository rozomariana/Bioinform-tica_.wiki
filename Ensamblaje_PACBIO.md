Explica y define el fundamento de PCABIO 
genwra un coido para colocar la imagen de ejemplo de a secuencia
Multiplexado: Uso de barcobs se asigna una secunaid a de adn especific aantes de mexclar a es como un primer que se une y este es el barcod 
fragmento pequeño oatra identifcar cual es
diferncia entre barcofd de identificacion de especies y barcod de secuenciacion
* [PACBIO] (https://www.pacb.com/connect/datasets/)
* Manda archivos .bam y .fasta despues de secuencias en PACBIO
* .bam
* Demultiplex obtener archvos indeipendeintes or cada indivuduo con el ´programa LIMA se demora demasiado. https://lima.how/get-started.html aca busco 
como sacar el codigo, aca sale es desmultiplexaod y si vbarcods.

Ahora si, primero vamos a convertir nuestro archivo, haganlo con salloc, no olviden cargar el modulo!!
. bam se origina de PACBIO O DE MAPEOS

PASAR DE BAM A FATQ
<img width="1362" height="659" alt="image" src="https://github.com/user-attachments/assets/9e02db70-39bc-42be-b841-e781459e84cf" />
bam2fastq -o pacbio_reads.fastq m64004_210929_143746.bc2008.bamA



1 contings significa que es una sola secuencia

Para revisar reportes de calidad cambia segu  el tipo de secuenciacion:
- UIlummina es fastqc
nanopore y pacbio es nano plot

:

/datacnmat01/ciencias/appsbio/conda/envs/VirDetector/bin/NanoPlot --fastq pacbio_reads.fastq -o nanoplot_out
se obtuenen html o el stas.txt

<img width="1259" height="154" alt="image" src="https://github.com/user-attachments/assets/e53eacd3-63cf-45ca-9a05-1f0f52ffe799" />

en ilumina un avlor a 30 es bueno en el preescor quility
pero en en nanoplot se mira segun el metodo de sencueic acion por ejemplo pacbio hifilt en ese  tiene que ser 20  en calida
( en pacbio es una maauor longitud en comparacion con illumina) se iusa una conversion a logartismo
ejemplo : 
valores mayores a 20 es bueno...
<img width="631" height="450" alt="image" src="https://github.com/user-attachments/assets/da287908-5c71-4530-a923-3467a7ac9eb2" />

PROCEOSO DE FILTRADO:
EEN PACBIO se hace proceso de remosion de adaptadores se elimina solo filtros por lontiud no s eusa trimomatic dado que ya antes se sacron los adaptadores se usa la base de datos para sacr los abrcodinds
pacbio usa esosa batcodin eso simpre lo envian entoces es una base de dtaos y esos ide tifica y saca los barcod pero para los adaptadores no tengo que espceificar el adaptador porque es ¿como muy estandar entomces uya lima so identifica y saca.


(base) [bio.pt@caldas01 Pacbio]$ /datacnmat01/ciencias/appsbio/conda/envs/nanopack/bin/seqkit stats pacbio_reads.fastq
file                format  type  num_seqs      sum_len  min_len  avg_len  max_len
pacbio_reads.fastq  FASTQ   DNA     14,605  132,317,737      960  9,059.8   23,479
(base) [bio.pt@caldas01 Pacbio]$ /datacnmat01/ciencias/appsbio/conda/envs/nanopack/bin/seqkit seq -m 1000 pacbio_reads.fastq -g > pacbio_filtered.fastq
/datacnmat01/ciencias/appsbio/conda/envs/nanopack/bin/seqkit seq -m 1000 pacbio_reads.fastq -g > pacbio_filtered.fa
se usa -g para remover los gaps
la lontud minima si cambia:


(base) [bio.pt@caldas01 Pacbio]$ /datacnmat01/ciencias/appsbio/conda/envs/nanopack/bin/seqkit stats pacbio_filtered.fastq
file                   format  type  num_seqs      sum_len  min_len  avg_len  max_len
pacbio_filtered.fastq  FASTQ   DNA     14,604  132,316,777    1,019  9,060.3   23,479

sbach:
Fly
16 nucleos
20 minutos 
pacbio highfly
parametro de trees -t es para oaralecilsa se usa el mismo numeor de nucleos es e es el valor que debe ir ahi en ambos hay que revisar lamforma de escribirlo

a comparar [Flye](https://github.com/mikolmogorov/Flye) y [HiFi Microbial Assembly](https://github.com/PacificBiosciences/HiFi-MAG-WDL).
para fludenbo acrgar python

SE HIZO UN ENSAMBKAE DE FLYE Y CON HIFFI PARA VER LAS DIFERENCIAS SE USO LUEGO QUEST PARA LAS ESTADISTICAS Y SE VISUALISO EL RESULT.TXT
ARCHIVOS .SH PARA CADA TIPO DE ENSAMBLAJE:

#!/bin/bash
#SBATCH -p normal #Particion (cola)
#SBATCH -N 1 # Numero de nodos
#SBATCH -n 16 # Numero de nucleos
#SBATCH -t 0-00:20 # limite de tiempo (D-HH:MM)
#SBATCH -o salida_fly1.out # Salida STDOUT
#SBATCH -e error_fly1.err # Salida STDERR
#SBATCH --mail-user=mariana.rozor@urosario.edu.co #Direccion e-mail a donde notificar el estado del trabajo
#SBATCH --mail-type=ALL #Especifica que eventos notificar al correo (ALL, BEGIN, END, REQUEUE, FAIL)

-------------------

module load python/3.6.6
/opt/ohpc/pub/compiler/python/3.6.6/bin/flye --pacbio-hifi pacbio_filtered.fastq --out-dir resultados_flye -t 16

#!/bin/bash
#SBATCH -p normal #Particion (cola)
#SBATCH -N 1 # Numero de nodos
#SBATCH -n 16 # Numero de nucleos
#SBATCH -t 0-00:20 # limite de tiempo (D-HH:MM)
#SBATCH -o salida_fly.out # Salida STDOUT
#SBATCH -e error_fly.err # Salida STDERR
#SBATCH --mail-user=mariana.rozor@urosario.edu.co #Direccion e-mail a donde notificar el estado del trabajo
#SBATCH --mail-type=ALL #Especifica que eventos notificar al correo (ALL, BEGIN, END, REQUEUE, FAIL)

/datacnmat01/ciencias/appsbio/conda/envs/appsbioNano/bin/hifiasm -o ensamblaje_hifi.asm -t 16 pacbio_filtered.fastq

-------------

/datacnmat01/ciencias/appsbio/conda/pkgs/quast-5.2.0-py39pl5321h4e691d4_3/opt/quast-5.2.0/quast.py assembly.fasta -o quast_fly_ensamblaje
flye:
<img width="1239" height="480" alt="image" src="https://github.com/user-attachments/assets/ddde4102-2999-4035-bf2b-08e10cf9a1b1" />

/datacnmat01/ciencias/appsbio/conda/pkgs/quast-5.2.0-py39pl5321h4e691d4_3/opt/quast-5.2.0/quast.py ecoli.asm.fasta -o quast_hifi_ensamblaje
hiffi:
<img width="1273" height="516" alt="image" src="https://github.com/user-attachments/assets/bcdda19a-bdff-40a7-9456-f51de4cce528" />


