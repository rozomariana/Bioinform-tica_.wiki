# 💻 Cluster HPC Caldas - Guía Completa con SLURM

## 🧠 Conceptos básicos

- **Sistema operativo:** Mac + Ubuntu  
- **Gestor de trabajos:** SLURM  

---

## 🏗️ Arquitectura del cluster

- **Nodo (Node):**  
  Cada CPU dentro del cluster  

- **Núcleos (Cores):**  
  Unidades de procesamiento dentro de cada CPU  

- Cada nodo tiene:  
  👉 **32 núcleos**

---

## ⚠️ Nodo central (Login Node)

- Administra todos los nodos  
- Es el punto de entrada al cluster  
- ❌ **No se deben ejecutar trabajos aquí**  
- ✔ Solo se usa para:
  - Enviar trabajos
  - Revisar archivos
  - Transferir datos  

---

## 🏢 Analogía del cluster

- **Cluster → Condominio**  
- **Particiones → Torres**  
- **Nodos → Apartamentos**  
- **Núcleos → Habitaciones**  

---

## 🧩 Particiones

- Agrupan nodos con características específicas  
- Ejemplo: `normal`, `long`, `gpu` (dependiendo del cluster)  
- Se seleccionan al enviar trabajos  

---

## ⚙️ SLURM (Simple Linux Utility for Resource Management)

Todos los comandos empiezan con **`s`**

---

## 📌 Comandos principales

### 🔎 Información del sistema

```
sinfo
```
- Muestra:
  - Particiones disponibles
  - Estado de nodos (idle, alloc, down)

---

```
scontrol show nodes
```
- Información detallada:
  - CPUs
  - memoria
  - estado del nodo  

---

### 🧪 Ejecución de trabajos

```
salloc
```
- Solicita recursos de forma interactiva  

---

```
srun
```
- Ejecuta comandos directamente en los nodos  
- Útil para pruebas rápidas  

---

```
sbatch script.sh
```
- Envía un script a la cola  
- Método más usado  

---

## 📊 Monitoreo de trabajos

```
squeue
```
- Ver trabajos en cola en tiempo real  

---

```
sacct
```
- Ver historial de trabajos  
- Estados comunes:
  - `RUNNING`
  - `PENDING`
  - `COMPLETED`
  - `FAILED`
  - `CANCELLED`

---

## ⏸️ Control de trabajos

```
scancel JOBID
```
- Cancela un trabajo  

```
scontrol hold JOBID
```
- Pausa un trabajo  

```
scontrol release JOBID
```
- Reanuda un trabajo  

---

## 📂 Transferencia de archivos

### Subir archivos al cluster

```bash
scp -i /home/marianarozor/bio.pt.pem -P 53841 archivo.txt \
bio.pt@loginpub-hpc.urosario.edu.co:/home/bio.pt/data/marianarozor
```

### Descargar archivos

```bash
scp -i bio.pt.pem -P 53841 bio.pt@loginpub-hpc.urosario.edu.co:/ruta/remota/archivo.txt .
```

---

## 📜 Estructura de un script SLURM

```bash
#!/bin/bash
#SBATCH -p normal          # Partición
#SBATCH -N 1               # Número de nodos
#SBATCH -n 2               # Número de núcleos
#SBATCH -t 0-00:05         # Tiempo (D-HH:MM)
#SBATCH -o salida.out      # STDOUT
#SBATCH -e error.err       # STDERR
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

# Comando a ejecutar
cat sanandres146.fa sanandres147.fa sanandres154.fa sanandres155.fa >> sanandresunido.fa
```

---

## ⚡ Parámetros importantes en SLURM

- `-p` → partición  
- `-N` → nodos  
- `-n` → núcleos (tasks)  
- `-t` → tiempo límite  
- `--mem` → memoria (opcional)  
- `-o` → archivo de salida  
- `-e` → archivo de errores  

👉 La memoria suele asignarse automáticamente según nodos y núcleos  

---

## 🧪 Buenas prácticas

- ❌ No ejecutar procesos en el nodo central  
- ✔ Usar `sbatch` para trabajos largos  
- ✔ Probar primero con `srun`  
- ✔ Pedir solo los recursos necesarios  
- ✔ Revisar errores en `.err`  

---

## ⚠️ Errores comunes

- `FAILED` → error en ejecución  
- `OUT_OF_MEMORY` → falta de memoria  
- `TIMEOUT` → se excedió el tiempo  
- `NODE_FAIL` → problema en nodo  

---

## 🧬 Flujo típico de trabajo

1. Conectarse al cluster  
2. Subir datos (`scp`)  
3. Crear script `.sh`  
4. Enviar trabajo:
   ```
   sbatch script.sh
   ```
5. Monitorear:
   ```
   squeue
   ```
6. Revisar resultados  

---

## 🧬 Objetivo biológico del análisis

Determinar mediante análisis de enriquecimiento funcional (Gene Ontology) y rutas metabólicas, los procesos biológicos regulados por isoformas alternativas que favorecen la especialización y supervivencia del parásito durante la infección crónica prolongada.

---

## 🧠 Conceptos clave adicionales

- **Cobertura (Coverage):**  
  Número de veces que una región del genoma es secuenciada  

- **Paralelización:**  
  Uso de múltiples núcleos para acelerar procesos  

- **Escalabilidad:**  
  Capacidad de aumentar recursos según necesidad  

---

## 🚀 Tips útiles

- Ver uso de CPU/memoria:
  ```
  top
  htop
  ```

- Ver espacio en disco:
  ```
  df -h
  ```

- Ver tamaño de archivos:
  ```
  du -sh *
  ```

---
