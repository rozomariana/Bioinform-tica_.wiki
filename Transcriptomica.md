module load fastqc
(base) [bio.pt@caldas01 rnaseq_reads]$ fastqc *.fastq
scp -i bio.pt.pem -P 53841 bio.pt@loginpub-hpc.urosario.edu.co:/home/bio.pt/data/marianarozor/clases/transcriptomica/rnaseq_reads/*fastqc.html /mnt/c/Users/Mariana\ Rozo/Downloads/

#TRANSICRIPTOMICA
#Se corre para cada tratamiento el mismo codigo  de rcorrector
#Un solo archivo.txt
va leer por linea del archico y eso es lo que va en line.left entonces toca ver los arvichos y hacer el docuemnto que se usara en el for loop

#!/bin/bash
#SBATCH -p normal #Particion (cola)
#SBATCH -N 1
#SBATCH -n 4
#SBATCH -t 00:20 # limite de tiempo (D-HH:MM)
#SBATCH -o salida_corrector.out # Salida STDOUT
#SBATCH -e error_corrector.err # Salida STDERR
#SBATCH --mail-user=paula.torres@urosario.edu.co #Direccion e-mail a donde notificar el estado del trabajo
#SBATCH --mail-type=ALL	#Especifica que eventos notificar al correo (ALL, BEGIN, END, REQUEUE, FAIL)

module load perl
for line in $(cat nombres_archivos.txt)
do
perl /opt/ohpc/pub/apps/rcorrector/run_rcorrector.pl -t 8 -1 $line.left.fq.gz -2 $line.right.fq.gz
done

nano nombres_archivos.txt
Sp_ds
Sp_hs
Sp_log
Sp_plat

#COMPARCION DE SECUENCIAS ANTES Y DEPSUES DE CORRECGIR

Antes:
@61G9EAAXX100520:5:100:10001:20086/1
AACAAAAATTCATTTCATTTCTTCCAGCATAAATGAAGGTAACTATAAACATGCACAATTTTAAAACC
+
GGGGGGGEGGGGGGGGEGGGGGGGGGGGGGDDFGGGGGFDGGGGGGGEFE?EEEEFEAFDFGE?EBC:
@61G9EAAXX100520:5:100:10002:14745/1
GGTAGTAGTAGCAGCAGCATTTGTGGAAGCTGAAGTAGGCAAGGTGCTGGGAGTAGATTCAACAGCCT
+

COR: 
@61G9EAAXX100520:5:100:10001:20086/1 l:2 m:6 h:8
AACAAAAATTCATTTCATTTCTTCCAGCATAAATGAAGGTAACTATAAACATGCACAATTTTAAAACC
+
GGGGGGGEGGGGGGGGEGGGGGGGGGGGGGDDFGGGGGFDGGGGGGGEFE?EEEEFEAFDFGE?EBC:
@61G9EAAXX100520:5:100:10002:14745/1 l:637 m:859 h:1055
GGTAGTAGTAGCAGCAGCATTTGTGGAAGCTGAAGTAGGCAAGGTGCTGGGAGTAGATTCAACAGCCT
+


#Eliminar los que tengan N=1 o Kmer erronos en muy pocas frecuencias se quitan las lecturas que tengan N
#TRIMITIN:
#!/bin/bash
#SBATCH -p normal #Particion (cola)
#SBATCH -N 1
#SBATCH -n 4
#SBATCH -t 00:20 # limite de tiempo (D-HH:MM)
#SBATCH -o salida_corrector.out # Salida STDOUT
#SBATCH -e error_corrector.err # Salida STDERR
#SBATCH --mail-user=paula.torres@urosario.edu.co #Direccion e-mail a donde notificar el estado del trabajo
#SBATCH --mail-type=ALL	#Especifica que eventos notificar al correo (ALL, BEGIN, END, REQUEUE, FAIL)

module load python/2.7.10
for line in $(cat nombres_archivos.txt)
do
python2 /opt/ohpc/pub/apps/TranscriptomeAssemblyTools/FilterUncorrectabledPEfastq.py \
$line.left.cor.fq.gz -2 $line.right.cor.fq.gz
done
 

Ahora es importante remover los adaptadores, con las secuencias obtenidas del paso anterior para esto vamos a utilizar trimgalore:

#!/bin/bash
#SBATCH -p normal #Particion (cola)
#SBATCH -N 1
#SBATCH -n 4
#SBATCH -t 00:20 # limite de tiempo (D-HH:MM)
#SBATCH -o salida_corrector.out # Salida STDOUT
#SBATCH -e error_corrector.err # Salida STDERR
#SBATCH --mail-user=paula.torres@urosario.edu.co #Direccion e-mail a donde notificar el estado del trabajo
#SBATCH --mail-type=ALL #Especifica que eventos notificar al correo (ALL, BEGIN, END, REQUEUE, FAIL)

module load python
for line in $(cat nombres_archivos.txt)
do
/home/bio.pt/data/TrimGalore-0.6.0/trim_galore \
--path_to_cutadapt /datacnmat01/biologia/usuarios/bio.pt/.conda/envs/Trim-galore/bin/cutadapt  \
--paired --phred33 --output_dir trimmed_reads --length 36 -q 5 \
--stringency 1 -e 0.1 unfixrm_$line.left.cor.fq unfixrm_$line.right.cor.fq
done



#TRNITY
#!/bin/bash
#SBATCH -p normal #Particion (cola)
#SBATCH -N 1
#SBATCH -n 4
#SBATCH -t 00:20 # limite de tiempo (D-HH:MM)
#SBATCH -o salida_corrector.out # Salida STDOUT
#SBATCH -e error_corrector.err # Salida STDERR
#SBATCH --mail-user=paula.torres@urosario.edu.co #Direccion e-mail a donde notificar el estado del trabajo
#SBATCH --mail-type=ALL	#Especifica que eventos notificar al correo (ALL, BEGIN, END, REQUEUE, FAIL)

module load python
for line in $(cat nombres_archivos.txt)
do
/home/bio.pt/data/TrimGalore-0.6.0/trim_galore \
--path_to_cutadapt /datacnmat01/biologia/usuarios/bio.pt/.conda/envs/Trim-galore/bin/cutadapt  \
--paired --phred33 --output_dir trimmed_reads --length 36 -q 5 \
--stringency 1 -e 0.1 unfixrm_$line.left.cor.fq -2 unfixrm_$line.right.cor.fq
done


#ENSAMBLAJE:

#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 10
#SBATCH -t 00-00:30:30
#SBATCH --mem=10G
#SBATCH -o ensamblaje.out
#SBATCH -e error_ensm.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load java11/11.0.13
module load perl/5.32.0
module load salmon
module load samtools
module load jellyfish
module load bowtie2/2.4.4
 
/datacnmat01/biologia/biologia.evolutiva/fabianc.salgado/POCtrinity/opt/trinity-2.9.1/Trinity \
--seqType fq --SS_lib_type RF --max_memory 10G --CPU 10  --left *.cor_val_1.fq \
--right *.cor_val_2.fq --output ./trinity_out


#Calidad
/datacnmat01/biologia/biologia.evolutiva/fabianc.salgado/POCtrinity/bin/TrinityStats.pl Trinity.fasta >> calidad.txt

#ruta de calidad y .fasta
cd /home/bio.pt/data/marianarozor/clases/transcriptomica/rnaseq_reads/trimmed_reads/trinity_out

