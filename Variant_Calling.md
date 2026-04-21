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

mkdir 06_ref_genome

curl --cookie jgi_session=/api/sessions/edb253f47ac230535ad4815aaa83308b --output download.20260406.121527.zip -d "{\"ids\":{\"Phytozome-523\":{\"file_ids\":[\"5cf92244ee2d26b76f024773\"],\"top_hit\":\"5cf92240ee2d26b76f024769\"}},\"api_version\":\"2\"}" -H "Content-Type: application/json" https://files-download.jgi.doe.gov/filedownload/

## or copy the file (reference genome) from the instructor data
mkdir 07_Mapping
cp /work/pbgg8900/instructor_data/Chocolate_Genome/Tcacao_523_v2.Chrom.0.fa /07_Mapping/

# copy the trimmed files to mapping folder from 03_trimmed folder

cp 03_trimmed/SRR7774165_trimmed_R1.fastq 07_mapping/
cp 03_trimmed/SRR7774165_trimmed_R2.fastq 07_mapping/
ls -l
``````
``````
# Index the reference genome

cd 07_Mapping/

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
``````
## step-8: create a GATK folder

cd 08_GATK
cp /scratch/cn14111/variant_calling/07_mapping/SRR7774165_sorted.bam . 
module load SAMtools/1.21-GCC-13.3.0
samtools flagstat SRR7774165_sorted.bam > SRR7774165_sorted.stats
(## give mapping percentage)
less SRR7774165_sorted.stats 
(## see the result)

# Copy the mapped_trimmed files from 07_mapping folder to 08_GATK folder

cp /scratch/cn14111/variant_calling/07_mapping/SRR7774165_trimmed_R1.fastq .
cp /scratch/cn14111/variant_calling/07_mapping/SRR7774165_trimmed_R2.fastq .

``````
``````
# Adding Read groups
head -n1 SRR7774165_trimmed_R1.fastq | cut -f 1 -d ' '
head -n1 SRR7774165_trimmed_R2.fastq | cut -f 1 -d ' '

# Run Picard

nano picard.sh

#!/bin/bash
#SBATCH --job-name=picard
#SBATCH --partition=batch
#SBATCH --account=pbgg8900
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=04:00:00
#SBATCH --output=picard_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling/08_mapping

module purge
ml picard/3.3.0-Java-17
java -jar $EBROOTPICARD/picard.jar \
                AddOrReplaceReadGroups \
                I=SRR7774165_sorted.bam \
                O=Final_SRR7774165_sorted_read_groups.bam \
                RGSM=SRR7774165 \
                RGLB=SRR7774165 \
                RGPL=illumina \
                RGPU=@SRR7774165.1

sbatch picard.sh

# Index picard output
samtools index Final_SRR7774165_sorted_read_groups.bam

``````
``````
# Remove and sort Duplicates

nano duplicates.sh

#!/bin/bash
#SBATCH --job-name=duplicates
#SBATCH --partition=batch
#SBATCH --account=pbgg8900
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=04:00:00
#SBATCH --output=duplicates_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling/08_GATK

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17
gatk MarkDuplicatesSpark \
        -I Final_SRR7774165_sorted_read_groups.bam \
        -M Final_SRR7774165_metrics_dup.txt \
        -O Final_SRR7774165_sorted_dup_reads.bam

sbatch duplicates.sh

# Index bam file
samtools index Final_SRR7774165_sorted_dup_reads.bam

``````
``````
# Alignment metrics

# Copy the reference genome from 07_mapping folder to 08_GATK folder
cp /scratch/cn14111/variant_calling/07_mapping/Tcacao_523_v2.Chrom.0.fa .

nano alignment_metrics.sh

#!/bin/bash
#SBATCH --job-name=alignment_metrics
#SBATCH --partition=batch
#SBATCH --account=pbgg8900
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=04:00:00
#SBATCH --output=alignment_metrics_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling/08_GATK

module purge
ml picard/3.3.0-Java-17
java -jar $EBROOTPICARD/picard.jar CollectAlignmentSummaryMetrics \
        R= Tcacao_523_v2.Chrom.0.fa\
        INPUT=Final_SRR7774165_sorted_dup_reads.bam \
        OUTPUT=Final_SRR7774165_Alignment_metrics.txt

sbatch alignment_metrics.sh

sacct

``````
``````
# Calling Variant

nano variant_calling.sh

#!/bin/bash
#SBATCH --job-name=variant_calling
#SBATCH --partition=batch
#SBATCH --account=pbgg8900
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=10:00:00
#SBATCH --output=variant_calling_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling/08_GATK

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17
module load SAMtools/1.21-GCC-13.3.0

gatk CreateSequenceDictionary -R Tcacao_523_v2.Chrom.0.fa
samtools faidx Tcacao_523_v2.Chrom.0.fa

gatk HaplotypeCaller \
        -R Tcacao_523_v2.Chrom.0.fa \
        -I Final_SRR7774165_sorted_dup_reads.bam \
        -O Final_SRR7774165_Variant_raw.vcf

sbatch variant_calling.sh

sacct
``````
``````
# Extracting SNPs and INDELS

nano extract_SNPs_and_INDELS.sh

#!/bin/bash
#SBATCH --job-name=extract_SNPs_and_INDELS
#SBATCH --partition=batch
#SBATCH --account=pbgg8900
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=08:00:00
#SBATCH --output=extract_SNPs_and_INDELS_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling/08_GATK

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk SelectVariants \
    -R Tcacao_523_v2.Chrom.0.fa \
    -V Final_SRR7774165_Variant_raw.vcf \
    -select-type SNP \
    -O Final_SRR7774165_SNP_raw.vcf

gatk SelectVariants \
    -R Tcacao_523_v2.Chrom.0.fa \
    -V Final_SRR7774165_Variant_raw.vcf \
    -select-type INDEL \
    -O Final_SRR7774165_INDEL_raw.vcf

sbatch extract_SNPs_and_INDELS.sh

sacct
``````

``````
# Filter SNPs and INDELS

nano filter_SNPs_and_INDELS.sh

#!/bin/bash
#SBATCH --job-name=filter_SNPs_and_INDELS
#SBATCH --partition=batch
#SBATCH --account=pbgg8900
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=10:00:00
#SBATCH --output=filter_SNPs_and_INDELS_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling/08_GATK

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk VariantFiltration \
    -R Tcacao_523_v2.Chrom.0.fa \
    -V Final_SRR7774165_SNP_raw.vcf \
    -O Final_SRR7774165_SNP_filtered.vcf \
    -filter-name "QD_filter" -filter-expression "QD < 2.0" \
    -filter-name "FS_filter" -filter-expression "FS > 60.0" \
    -filter-name "MQ_filter" -filter-expression "MQ < 40.0" \
    -filter-name "SOR_filter" -filter-expression "SOR > 4.0"

gatk VariantFiltration \
    -R Tcacao_523_v2.Chrom.0.fa \
    -V Final_SRR7774165_INDEL_raw.vcf \
    -O Final_SRR7774165_INDEL_filtered.vcf \
    -filter-name "QD_filter" -filter-expression "QD < 2.0" \
    -filter-name "FS_filter" -filter-expression "FS > 200.0" \
    -filter-name "SOR_filter" -filter-expression "SOR > 10.0"

sbatch filter_SNPs_and_INDELS.sh

sacct
``````
``````
# Remove filtered variants

nano filtered_variants.sh

#!/bin/bash
#SBATCH --job-name=filtered_variants
#SBATCH --partition=batch
#SBATCH --account=pbgg8900
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=10:00:00
#SBATCH --output=filtered_variants_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling/08_GATK

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk SelectVariants \
    --exclude-filtered \
    -V Final_SRR7774165_SNP_filtered.vcf \
    -O Final_SRR7774165_BR_SNP_filtered.vcf

gatk SelectVariants \
    --exclude-filtered \
    -V Final_SRR7774165_INDEL_filtered.vcf \
    -O Final_SRR7774165_BR_INDEL_filtered.vcf


sbatch filtered_variants.sh 

sacct
``````
``````
# Base Recalibration

nano base_recalibration.sh

#!/bin/bash
#SBATCH --job-name=base_recalibration
#SBATCH --partition=batch
#SBATCH --account=pbgg8900
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=10:00:00
#SBATCH --output=base_recalibration_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling/08_GATK

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk BaseRecalibrator \
    -R Tcacao_523_v2.Chrom.0.fa \
    -I Final_SRR7774165_sorted_dup_reads.bam \
    --known-sites Final_SRR7774165_BR_SNP_filtered.vcf \
    --known-sites Final_SRR7774165_BR_INDEL_filtered.vcf \
    -O Final_SRR7774165_Recalibration_data.table

sbatch base_recalibration.sh

sacct

``````
``````
# Apply Base Recalibration

nano apply_base_recalibration.sh

#!/bin/bash
#SBATCH --job-name=apply_base_recalibration
#SBATCH --partition=batch
#SBATCH --account=pbgg8900
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=10:00:00
#SBATCH --output=apply_base_recalibration_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling/08_GATK

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk ApplyBQSR \
    -R Tcacao_523_v2.Chrom.0.fa \
    -I Final_SRR7774165_sorted_dup_reads.bam \
    --bqsr-recal-file Final_SRR7774165_recalibration_data.table \
    -O Final_SRR7774165_BR_reads.bam

sbatch apply_base_recalibration.sh

sacct
``````
``````
# Variant calling after recalibration

nano variant_calling_after_recalibration.sh

#!/bin/bash
#SBATCH --job-name=variant_calling_after_recalibration
#SBATCH --partition=batch
#SBATCH --account=pbgg8900
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=10:00:00
#SBATCH --output=variant_calling_after_recalibration_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling/08_GATK

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk HaplotypeCaller \
    -R Tcacao_523_v2.Chrom.0.fa \
    -I Final_SRR7774165_BR_reads.bam \
    -O Final_SRR7774165_BR_Variant_raw.g.vcf \
    -ERC GVCF

sbatch variant_calling_after_recalibration.sh

sacct
``````

``````
# Joint genotyping (step-20)

nano joint_genotyping.sh

#!/bin/bash
#SBATCH --job-name=joint_genotyping
#SBATCH --partition=batch
#SBATCH --account=pbgg8900
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=10:00:00
#SBATCH --output=joint_genotyping_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling/08_GATK

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk GenomicsDBImport \
    --genomicsdb-workspace-path my_database \
    --intervals Chromosome_1
    --intervals Chromosome_2
    --intervals Chromosome_3
    --intervals Chromosome_4
    --intervals Chromosome_5
    --intervals Chromosome_6
    --intervals Chromosome_7
    --intervals Chromosome_8
    --intervals Chromosome_9
    --intervals Chromosome_10
    --variant Final_SRR7774165_BR_Variant_raw.g.vcf

gatk GenotypeGVCFs \
    -R Tcacao_523_v2.Chrom.0.fa \
    -V gendb://my_database \
    -O Final_All_sample.vcf

sbatch joint_genotyping.sh

sacct
``````

``````
# Reextract SNPs and INDELS (step-21)

nano reextract_SNPs_and_INDELS.sh

#!/bin/bash
#SBATCH --job-name=reextract_SNPs_and_INDELS
#SBATCH --partition=batch
#SBATCH --account=pbgg8900
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=10:00:00
#SBATCH --output=reextract_SNPs_and_INDELS_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling/08_GATK

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk SelectVariants \
    -R Tcacao_523_v2.Chrom.0.fa \
    -V Final_All_sample.vcf \
    -select-type SNP \
    -O All_sample_final_SNP.vcf

gatk SelectVariants \
    -R Tcacao_523_v2.Chrom.0.fa \
    -V Final_All_sample.vcf \
    -select-type INDEL \
    -O All_sample_final_INDEL.vcf

sbatch reextract_SNPs_and_INDELS.sh

sacct
``````
``````
# Refilter SNPs and INDELS (step-22)

nano refilter_SNPs_and_INDELS.sh

#!/bin/bash
#SBATCH --job-name=refilter_SNPs_and_INDELS
#SBATCH --partition=batch
#SBATCH --account=pbgg8900
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=10:00:00
#SBATCH --output=refilter_SNPs_and_INDELS_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling/08_GATK

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk VariantFiltration \
    -R Tcacao_523_v2.Chrom.0.fa \
    -V All_sample_final_SNP.vcf \
    -O All_sample_final_SNP_filtered.vcf \
    -filter-name "QD_filter" -filter-expression "QD < 2.0" \
    -filter-name "FS_filter" -filter-expression "FS > 60.0" \
    -filter-name "MQ_filter" -filter-expression "MQ < 40.0" \
    -filter-name "SOR_filter" -filter-expression "SOR > 4.0"

gatk VariantFiltration \
    -R Tcacao_523_v2.Chrom.0.fa \
    -V All_sample_final_INDEL.vcf \
    -O All_sample_final_INDEL_filtered.vcf \
    -filter-name "QD_filter" -filter-expression "QD < 2.0" \
    -filter-name "FS_filter" -filter-expression "FS > 200.0" \
    -filter-name "SOR_filter" -filter-expression "SOR > 10.0"

sbatch refilter_SNPs_and_INDELS.sh

sacct
``````

``````
# Filter VCF for missing data and Minor allele frequency (maf)
(step-23)
nano maf.sh

#!/bin/bash
#SBATCH --job-name=step23_maf_missing
#SBATCH --partition=batch
#SBATCH --account=pbgg8900
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=04:00:00
#SBATCH --output=step23_maf_missing_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /scratch/cn14111/variant_calling/08_GATK

module purge
module load BCFtools/1.21-GCC-13.3.0

bcftools view \
    -i 'F_MISSING<=0.5 && MAF>=0.05' \
    All_sample_final_SNP.vcf \
    -o All_sample_50_MAF_filtered.vcf

sbatch maf.sh

sacct
``````



