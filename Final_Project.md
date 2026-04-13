``````
cd /work/pbgg8900/cn14111
mkdir Final_project
cd Final_project
``````
``````
mkdir 01_rawdata
mkdir 02_fastqc_raw
mkdir 03_trimmed
mkdir 04_fastqc_trimmed
mkdir 05_multiqc
mkdir 06_reference
mkdir 07_mapping
mkdir 08_GATK

``````
``````
# step-1
cd 01_rawdata
cp /work/pbgg8900/instructor_data/Final_Exam_Data_PBGG8900/*.fq.gz .
ls
``````
``````
# step-2

nano fastqc.sh

#!/bin/bash
#SBATCH --job-name=fastqc
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=1:00:00
#SBATCH --output=fastqc_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/Final_Project

module purge
module load FastQC/0.12.1-Java-11

fastqc -o 02_fastqc_raw 01_rawdata/*.fq.gz

sbatch fastqc.sh
sacct

``````
``````
cd 06_reference
# download reference genome
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/041/721/615/GCA_041721615.1_ASM4172161v1/GCA_041721615.1_ASM4172161v1_genomic.fna.gz
ls
# unzip
gunzip GCA_041721615.1_ASM4172161v1_genomic.fna.gz
# rename file
mv GCA_041721615.1_ASM4172161v1_genomic.fna sweetgum_reference.fa
ls
``````