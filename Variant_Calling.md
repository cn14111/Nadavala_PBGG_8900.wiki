``````
cd /scratch/cn14111/
mkdir variant_calling
ls -l
``````
``````
cd variant_calling/
mkdir 01_raw_data
mkdir 02_fastqc_raw
mkdir 03_trimmed
mkdir 04_fastqc_trimmed
mkdir 05_multiqc
ls -l
``````
``````
## Step-1: download the fastq file from ncbi
nano ncbi.sh

#!/bin/bash
#SBATCH --job-name=ncbi
#SBATCH --partition=batch               
#SBATCH --ntasks=1                      
#SBATCH --cpus-per-task=8               
#SBATCH --mem=32G                       
#SBATCH --time=1:00:00                  
#SBATCH --output=ncbi_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling

module load SRA-Toolkit/3.2.0-gompi-2024a

prefetch SRR7774165 --output-directory 01_raw_data

fasterq-dump --split-files 01_raw_data/SRR7774165/SRR7774165.sra \
--outdir 01_raw_data

sbatch nacbi.sh

sacct
``````
``````
Step-2: Run FastQC on files

nano fastqc.sh

#!/bin/bash
#SBATCH --job-name=fastqc
#SBATCH --partition=batch               
#SBATCH --ntasks=1                     
#SBATCH --cpus-per-task=8               
#SBATCH --mem=32G                       
#SBATCH --time=1:00:00                  
#SBATCH --output=fastqc%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling

module purge
module load FastQC/0.12.1-Java-11
fastqc -o 02_fastqc_raw \
01_raw_data/SRR7774165_1.fastq \
01_raw_data/SRR7774165_2.fastq

sbatch fastqc.sh

sacct
``````
``````
Step-3:Trim raw reads

nano trim.sh

#!/bin/bash
#SBATCH --job-name=Trim
#SBATCH --partition=batch               
#SBATCH --ntasks=1                      
#SBATCH --cpus-per-task=8               
#SBATCH --mem=32G                       
#SBATCH --time=1:00:00                  
#SBATCH --output=Trim_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling
module load cutadapt/4.9

cutadapt \
-a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA \
-A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT \
-q 20,20 -m 30 \
--pair-filter=any \
-o 03_trimmed/SRR7774165_trimmed_R1.fastq \
-p 03_trimmed/SRR7774165_trimmed_R2.fastq \
01_raw_data/SRR7774165_1.fastq \
01_raw_data/SRR7774165_2.fastq

sbatch trim.sh

sacct
``````
``````
Step-4&5: Run FastQC and multiQC again on both files

nano fastqc_trimmed.sh

#!/bin/bash
#SBATCH --job-name=fastqc_trimmed
#SBATCH --partition=batch               
#SBATCH --ntasks=1                      
#SBATCH --cpus-per-task=8               
#SBATCH --mem=32G                       
#SBATCH --time=1:00:00                  
#SBATCH --output=fastqc_trimmed%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling

module purge
module load FastQC
fastqc -o 04_fastqc_trimmed \
03_trimmed/SRR7774165_trimmed_R1.fastq \
03_trimmed/SRR7774165_trimmed_R2.fastq

sbatch fastqc_trimmed.sh

sacct
``````
``````
## 5. multiqc

nano multiqc.sh

#!/bin/bash
#SBATCH --job-name=multiqc
#SBATCH --partition=batch               
#SBATCH --ntasks=1                      
#SBATCH --cpus-per-task=8               
#SBATCH --mem=32G                       
#SBATCH --time=1:00:00                  
#SBATCH --output=multiqc_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling

module purge
module load MultiQC

multiqc 02_fastqc_raw 04_fastqc_trimmed -o 05_multiqc

sbatch multiqc.sh

sacct
``````
``````
Step-6: download reference genome (chocolate genome)

curl --cookie jgi_session=/api/sessions/edb253f47ac230535ad4815aaa83308b --output download.20260406.121527.zip -d "{\"ids\":{\"Phytozome-523\":{\"file_ids\":[\"5cf92244ee2d26b76f024773\"],\"top_hit\":\"5cf92240ee2d26b76f024769\"}},\"api_version\":\"2\"}" -H "Content-Type: application/json" https://files-download.jgi.doe.gov/filedownload/

## or copy the file from the instructor data
mkdir 06_Mapping
cp /work/pbgg8900/instructor_data/Chocolate_Genome/Tcacao_523_v2.Chrom.0.fa /06_Mapping/

# copy the trimmed files to mapping folder from 03_trimmed folder

cp 03_trimmed/SRR7774165_trimmed_R1.fastq 07_mapping/
cp 03_trimmed/SRR7774165_trimmed_R2.fastq 07_mapping/
ls -l
``````
``````
# Index the reference genome

cd 06_Mapping/

# Module load BWA and SAMtools

module spider BWA
#(module spider BWA/0.7.18-GCCcore-13.3.0)
module spider SAMtools
#(module spider SAMtools/1.21-GCC-13.3.0)

module load BWA/0.7.18-GCCcore-13.3.0
bwa index Tcacao_523_v2.Chrom.0.fa
``````
``````
# Read alignment/mapping

nano mapping.sh

#!/bin/bash
#SBATCH --job-name=mapping
#SBATCH --partition=batch
#SBATCH --account=pbgg8900
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=04:00:00
#SBATCH --output=mapping_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling/07_mapping

module purge
module load BWA/0.7.18-GCCcore-13.3.0
module load SAMtools/1.21-GCC-13.3.0

bwa mem Tcacao_523_v2.Chrom.0.fa \
SRR7774165_trimmed_R1.fastq \
SRR7774165_trimmed_R2.fastq | \
samtools view -bS -o SRR7774165.bam

samtools sort SRR7774165.bam -o SRR7774165_sorted.bam

sbatch mapping.sh

sacct
``````
``````
##Homework
# convert BAM to SAM

module load SAMtools/1.21-GCC-13.3.0
samtools view -h SRR7774165_sorted.bam > SRR7774165.sam

# Mapping percentage
samtools flagstat SRR7774165_sorted.bam > mapping_stats.txt

# To see the result
cat mapping_stats.txt

## Total of 75.12% of reads were successfully mapped to the reference genome.
``````





