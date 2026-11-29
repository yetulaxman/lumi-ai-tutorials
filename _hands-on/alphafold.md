---
topic: llms
title: Tutorial1 - Interactive visualisation for protein fold analysis
---
# Tutorial: Running AlphaFold2 with a Reduced Database on LUMI

## Overview

This tutorial demonstrates how to run AlphaFold2 on LUMI using:

- An AMD GPU-enabled AlphaFold2 container
- The reduced AlphaFold database installation
- Singularity/Apptainer containers
- GPU-accelerated structure prediction and relaxation

The reduced database setup substantially decreases storage requirements compared to the full AlphaFold2 database while still enabling high-quality protein structure prediction.

# Prerequisites

Before starting, ensure you have access to:

- A LUMI project allocation
- GPU resources on LUMI
- Singularity/Apptainer
- Sufficient storage under `/scratch`
- AlphaFold2 input sequences in FASTA format

Throughout this tutorial, we use the following project directory:

```bash
/scratch/project_xxxxx/$USER/alphafold2
```

# Step 1: Build the AlphaFold2 Container

The AlphaFold2 container image can be built directly from the Pawsey container registry:

```bash
singularity build \
    alphafold2-amd-gpu_rocm6.1.1.sif \
    docker://quay.io/pawsey/alphafold2-amd-gpu:rocm6.1.1
```

This command downloads the Docker image and converts it into a local Singularity Image Format (SIF) image.

After the build completes, the following container image will be available:

```text
alphafold2-amd-gpu_rocm6.1.1.sif
```
**Note**: CSC/LUMI users: For custom container development, consider starting with the LUMI-AI factory base images available through in the  container registry. Install AF2 machinery on the top of base images. These images are tailored for the LUMI software environment and can serve as a foundation for building your own applications and workflows. Documentation: https://docs.lumi-supercomputer.eu/software/installing/container-frameworks/container-images/

# Step 2: Download the Reduced AlphaFold Database

The reduced AlphaFold database was downloaded on **March 26, 2026** using the official AlphaFold download script included in the AlphaFold repository. Navigate to the AlphaFold scripts directory and run:

```bash
./download_all_data.sh \
    /scratch/project_xxx/$USER/alphafold2/AF2_reduced_db \
    reduced_dbs
```

The downloaded database will be stored in:

```bash
/scratch/project_xxxx/$USER/alphafold2/AF2_reduced_db
```
The reduced database installation contains:
- UniRef90
- MGnify
- Small BFD
- PDB70
- PDB template structures (mmCIF)

Compared to the full AlphaFold database, this configuration significantly reduces storage requirements while maintaining good prediction performance.

# Step 3: Prepare an Input Sequence

Create a FASTA file inside the examples directory:
```bash
mkdir -p examples
```
Example FASTA file:

```text
>example_protein
MSEQNNTEMTFQIQRIYTKDISFEAPNAPHVFQKDW...
```

# Step 4: Create the Batch Script

Create a file called:

```bash
AF2_lumi_batch.sh
```
with the following contents:

```bash
#!/bin/bash
#SBATCH --job-name=alphafold2
#SBATCH --partition=standard-g
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --gpus-per-node=1
#SBATCH --cpus-per-task=8
#SBATCH --time=04:00:00
#SBATCH --account=<PROJECT_ID>

export OMP_NUM_THREADS=1

BIND_DIRS="/pfs,/scratch,/flash,/appl,/usr/lib64/libcxi.so.1,/opt/cray,/var/spool/slurmd"
set -x
REF_DIR='/scratch/project_xxxxx/$USER/alphafold2/AF2_reduced_db'
# Required for stable GPU execution
export XLA_FLAGS="--xla_gpu_autotune_level=0"
srun singularity exec \
    -B /scratch/project_xxxxx/$USER/alphafold2 \
    -B ${BIND_DIRS} \
    alphafold2-amd-gpu_rocm6.1.1.sif \
    python /opt/alphafold/run_alphafold.py \
    --fasta_paths=/scratch/project_xxxxx/$USER/alphafold2/examples/example.fasta \
    --model_preset=monomer \
    --use_gpu_relax=True \
    --benchmark=False \
    --uniref90_database_path=${REF_DIR}/uniref90/uniref90.fasta \
    --mgnify_database_path=${REF_DIR}/mgnify/mgy_clusters_2022_05.fa \
    --pdb70_database_path=${REF_DIR}/pdb70/pdb70 \
    --data_dir=${REF_DIR} \
    --template_mmcif_dir=${REF_DIR}/pdb_mmcif/mmcif_files \
    --obsolete_pdbs_path=${REF_DIR}/pdb_mmcif/obsolete.dat \
    --small_bfd_database_path=${REF_DIR}/small_bfd/bfd-first_non_consensus_sequences.fasta \
    --output_dir=/scratch/project_xxxxx/$USER/alphafold2/output2/${SLURM_JOB_ID} \
    --max_template_date=2023-05-14 \
    --db_preset=reduced_dbs \
    --logtostderr \
    --hhsearch_binary_path=/opt/hh-suite/bin/hhsearch \
    --hhblits_binary_path=/opt/hh-suite/bin/hhblits
```

# Step 5: Submit the Job

Submit the batch script to Slurm:

```bash
sbatch AF2_lumi_batch.sh
```

Monitor the job:

```bash
squeue -u $USER
```

# Step 6: Monitor Output

View the Slurm output:

```bash
tail -f slurm-<jobid>.out
```

Monitor errors:

```bash
tail -f slurm-<jobid>.err
```

# Step 7: Examine Results

Results are written to:

```bash
/scratch/project_xxxx/$USER/alphafold2/output2/<SLURM_JOB_ID>
```

In this tutorial you learned *ow to:

1. Build the AlphaFold2 RO*m container image.
2. Download the*AlphaFold reduced database.
3. Pre*are an input FASTA file.
4. Create*a Slurm batch script.
5. Launch Al*haFold2 on LUMI GPUs.
6. Monitor e*ecution.
7. Analyze the generated *rotein structure predictions.

Thi* workflow provides a lightweight a*d reproducible AlphaFold2 deployment suitable for training, testing, and production-scale protein structure prediction on LUMI.
