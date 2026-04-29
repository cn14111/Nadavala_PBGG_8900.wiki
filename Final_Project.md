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

nano unzip.sh

#!/bin/bash
#SBATCH --job-name=unzip
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=16gb
#SBATCH --time=02:00:00
#SBATCH --output=unzip_%j.out
#SBATCH --error=unzip_%j.err

cd /work/pbgg8900/cn14111/Final_Project/01_rawdata

for f in *.fq.gz; do
    gunzip ${f} &
done

sbatch unzip.sh
sacct
``````
``````
# step-2 FastQC of Raw Data

nano fastqc.sh

#!/bin/bash
#SBATCH --job-name=fastqc
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=1:00:00
#SBATCH --output=fastqc_%j.out
#SBATCH --error=fastqc_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load FastQC/0.12.1-Java-11

fastqc -o 02_fastqc_raw -t 8 01_rawdata/*.fq

sbatch fastqc.sh
sacct

``````
``````
# step-3 Trim your reads

nano trim.sh

#!/bin/bash
#SBATCH --job-name=trim
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=6:00:00
#SBATCH --output=trim_%j.out
#SBATCH --error=trim_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load cutadapt/4.9-GCCcore-13.3.0

for fq in 01_rawdata/*.fq;do
    sample=$(basename "$fq" .fq)

    cutadapt \
    -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA \
    -q 20 \
    -m 30 \
    -o 03_trimmed/${sample}_trimmed.fq \
    "$fq"
done

sbatch trim.sh

sacct

``````
``````
# step-4 Fastqc of trimmed data

nano fastqc_trimmed.sh

#!/bin/bash
#SBATCH --job-name=fastqc_trim
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=1:00:00
#SBATCH --output=fastqc_trimmed_%j.out
#SBATCH --error=fastqc_trimmed_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load FastQC/0.12.1-Java-11

fastqc -o 04_fastqc_trimmed/ -t 8 03_trimmed/*_trimmed.fq

sbtach fastqc_trimmed.sh

sacct
``````

``````
# step-5 MultiQC

nano multiqc.sh

#!/bin/bash
#SBATCH --job-name=multiqc_trim
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=1:00:00
#SBATCH --output=multiqc_trimmed_%j.out
#SBATCH --error=multiqc_trimmed_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load MultiQC/1.28-foss-2024a

multiqc 04_fastqc_trimmed/ -o 05_multiqc/

sbatch multiqc.sh

sacct
``````
``````
# step-6 Download the reference genome
cd 06_reference
# download reference genome
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/041/721/615/GCA_041721615.1_ASM4172161v1/GCA_041721615.1_ASM4172161v1_genomic.fna.gz
ls
# unzip
gunzip GCA_041721615.1_ASM4172161v1_genomic.fna.gz
# rename file
mv GCA_041721615.1_ASM4172161v1_genomic.fna sweetgum_reference.fa
ls

# Index reference genome
module load BWA/0.7.18-GCCcore-13.3.0
bwa index sweetgum_reference.fa

``````
``````
# step-7 Read alignment / mapping

nano mapping.sh

#!/bin/bash
#SBATCH --job-name=mapping
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=24:00:00
#SBATCH --output=mapping_%j.out
#SBATCH --error=mapping_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load BWA/0.7.17-GCCcore-11.3.0
module load SAMtools/1.16.1-GCC-11.3.0


for fq in 07_mapping/*_trimmed.fq; do
    sample=$(basename "$fq" _trimmed.fq)

    bwa mem -t 8 07_mapping/sweetgum_reference.fa ${fq} \
         | samtools view -bSh \
         | samtools sort -o 07_mapping/${sample}_sorted.bam

    samtools index 07_mapping/${sample}_sorted.bam

done

sbatch mapping.sh
sacct
``````
``````
# step-8 percentage of mapped reads

# copy bam files to 08_GATK folder from 07_mapping folder
cp 07_mapping/*_sorted.bam 08_GATK/
cp 07_mapping/*_sorted.bam.bai 08_GATK/

# copy reference genome to GATK folder
cp 07_mapping/sweetgum_reference.fa 08_GATK/


cd 08_GATK/
ls

cd ..

nano flagstat.sh

#!/bin/bash
#SBATCH --job-name=flagstat
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=2:00:00
#SBATCH --output=flagstat_%j.out
#SBATCH --error=flagstat_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load SAMtools/1.21-GCC-13.3.0

for bam in 08_GATK/*_sorted.bam; do
    sample=$(basename "$bam" _sorted.bam)

    samtools flagstat ${bam} > 08_GATK/${sample}_sorted.stats

done

sbatch flagstat.sh
sacct
``````
``````
# step-9 Adding Read Groups

nano readgroups.sh

#!/bin/bash
#SBATCH --job-name=readgroups
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=24:00:00
#SBATCH --output=readgroups_%j.out
#SBATCH --error=readgroups_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load picard/3.3.0-Java-17
module load SAMtools/1.21-GCC-13.3.0

for bam in 08_GATK/*_sorted.bam; do
    sample=$(basename "$bam" _sorted.bam)

    java -jar $EBROOTPICARD/picard.jar \
        AddOrReplaceReadGroups \
        I=08_GATK/${sample}_sorted.bam \
        O=08_GATK/${sample}_sorted_read_groups.bam \
        RGSM=${sample} \
        RGLB=${sample} \
        RGPL=illumina \
        RGPU=@${sample}.1

    # Index the picard output
    samtools index 08_GATK/${sample}_sorted_read_groups.bam

done

sbatch readgroups.sh
sacct
``````
``````
# step-10 Remove and Sort Duplicates

nano markduplicates.sh

#!/bin/bash
#SBATCH --job-name=markdup
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=24:00:00
#SBATCH --output=markdup_%j.out
#SBATCH --error=markdup_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17
module load SAMtools/1.21-GCC-13.3.0

for bam in 08_GATK/*_sorted_read_groups.bam; do
    sample=$(basename "$bam" _sorted_read_groups.bam)

    gatk MarkDuplicatesSpark \
        -I 08_GATK/${sample}_sorted_read_groups.bam \
        -M 08_GATK/${sample}_metrics_dup.txt \
        -O 08_GATK/${sample}_sorted_dup.bam
    
    # Index bam file
    samtools index 08_GATK/${sample}_sorted_dup.bam

done

sbatch markduplicates.sh
sacct
``````
``````
# step-11 Alignment Matrices using Picard

nano alignment_metrics.sh

#!/bin/bash
#SBATCH --job-name=metrics
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=10:00:00
#SBATCH --output=metrics_%j.out
#SBATCH --error=metrics_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load picard/3.3.0-Java-17

for bam in 08_GATK/*_sorted_dup.bam; do
    sample=$(basename "$bam" _sorted_dup.bam)

    java -jar $EBROOTPICARD/picard.jar CollectAlignmentSummaryMetrics \
        R=08_GATK/sweetgum_reference.fa \
        INPUT=08_GATK/${sample}_sorted_dup.bam \
        OUTPUT=08_GATK/${sample}_Alignment_metrics.txt

done

sbatch alignment_metrics.sh
sacct
``````
``````
# step-12 Calling Variant (first variant calling)

nano first_variant_calling_raw.sh

#!/bin/bash
#SBATCH --job-name=first_variant_calling
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=72:00:00
#SBATCH --output=first_variant_calling_%j.out
#SBATCH --error=first_variant_calling_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17
module load SAMtools/1.21-GCC-13.3.0


gatk CreateSequenceDictionary -R 08_GATK/sweetgum_reference.fa
samtools faidx 08_GATK/sweetgum_reference.fa

for bam in 08_GATK/*_sorted_dup.bam; do
    sample=$(basename "$bam" _sorted_dup.bam)

    gatk HaplotypeCaller \
        -R 08_GATK/sweetgum_reference.fa \
        -I 08_GATK/${sample}_sorted_dup.bam \
        -O 08_GATK/${sample}_Variant_raw.vcf

done

sbatch first_variant_calling_raw.sh
sacct
``````
``````
# step-13 Extracting SNPs and Indels

nano extract_SNPs_and_INDELS.sh

#!/bin/bash
#SBATCH --job-name=extract_SNPs_and_INDELS
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=10:00:00
#SBATCH --output=extract_SNPs_and_INDELS_%j.out
#SBATCH --error=extract_SNPs_and_INDELS_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

for vcf in 08_GATK/*_Variant_raw.vcf; do
    sample=$(basename "$vcf" _Variant_raw.vcf)

    # Extract SNPs
    gatk SelectVariants \
        -R 08_GATK/sweetgum_reference.fa \
        -V 08_GATK/${sample}_Variant_raw.vcf \
        -select-type SNP \
        -O 08_GATK/${sample}_SNP_raw.vcf

    # Extract Indels
    gatk SelectVariants \
        -R 08_GATK/sweetgum_reference.fa \
        -V 08_GATK/${sample}_Variant_raw.vcf \
        -select-type INDEL \
        -O 08_GATK/${sample}_INDEL_raw.vcf

done

sbatch extract_SNPs_and_INDELS.sh
sacct
``````
``````
# step-14 Filter SNPs and Indels

nano filter_SNPs_and_INDELS.sh

#!/bin/bash
#SBATCH --job-name=filter_SNPs_and_INDELS
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=10:00:00
#SBATCH --output=filter_SNPs_and_INDELS_%j.out
#SBATCH --error=filter_SNPs_and_INDELS_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

for sample_snp in 08_GATK/*_SNP_raw.vcf; do
    sample=$(basename "$sample_snp" _SNP_raw.vcf)

    # Filter SNPs
    gatk VariantFiltration \
        -R 08_GATK/sweetgum_reference.fa \
        -V 08_GATK/${sample}_SNP_raw.vcf \
        -O 08_GATK/${sample}_SNP_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0"

    # Filter Indels
    gatk VariantFiltration \
        -R 08_GATK/sweetgum_reference.fa \
        -V 08_GATK/${sample}_INDEL_raw.vcf \
        -O 08_GATK/${sample}_INDEL_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"

done

sbatch filter_SNPs_and_INDELS.sh
sacct
``````
``````
# step-15 Remove Filtered Variants

nano remove_filtered_SNPs_and_INDELS.sh

#!/bin/bash
#SBATCH --job-name=remove_filtered_SNPs_and_INDELS
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=10:00:00
#SBATCH --output=remove_filtered_SNPs_and_INDELS_%j.out
#SBATCH --error=remove_filtered_SNPs_and_INDELS_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

for sample_snp in 08_GATK/*_SNP_filtered.vcf; do
    sample=$(basename "$sample_snp" _SNP_filtered.vcf)

    gatk SelectVariants \
        --exclude-filtered \
        -V 08_GATK/${sample}_SNP_filtered.vcf \
        -O 08_GATK/${sample}_BR_SNP_filtered.vcf

    gatk SelectVariants \
        --exclude-filtered \
        -V 08_GATK/${sample}_INDEL_filtered.vcf \
        -O 08_GATK/${sample}_BR_INDEL_filtered.vcf

done

sbatch remove_filtered_SNPs_and_INDELS.sh
sacct
``````
``````
# step-16&17 Base Recalibration & Apply BQSR

nano base_recalibration.sh

#!/bin/bash
#SBATCH --job-name=base_recalibration
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=24:00:00
#SBATCH --output=base_recalibration_%j.out
#SBATCH --error=base_recalibration_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

for bam in 08_GATK/*_sorted_dup.bam; do
    sample=$(basename "$bam" _sorted_dup.bam)

    # Base Recalibration
    gatk BaseRecalibrator \
        -R 08_GATK/sweetgum_reference.fa \
        -I 08_GATK/${sample}_sorted_dup.bam \
        --known-sites 08_GATK/${sample}_BR_SNP_filtered.vcf \
        --known-sites 08_GATK/${sample}_BR_INDEL_filtered.vcf \
        -O 08_GATK/${sample}_Recalibration_data.table

    # Apply BQSR
    gatk ApplyBQSR \
        -R 08_GATK/sweetgum_reference.fa \
        -I 08_GATK/${sample}_sorted_dup.bam \
        -bqsr 08_GATK/${sample}_Recalibration_data.table \
        -O 08_GATK/${sample}_BR_reads.bam

done

sbatch base_recalibration.sh
sacct
``````
``````
# step-17 Variant Calling (final variant calling)

nano final_variant_calling.sh

#!/bin/bash
#SBATCH --job-name=final_variant_calling
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=72:00:00
#SBATCH --output=final_variant_calling_%j.out
#SBATCH --error=final_variant_calling_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

for bam in 08_GATK/*_BR_reads.bam; do
    sample=$(basename "$bam" _BR_reads.bam)

    gatk HaplotypeCaller \
        -R 08_GATK/sweetgum_reference.fa \
        -I 08_GATK/${sample}_BR_reads.bam \
        -O 08_GATK/${sample}_BR_Variant_raw.g.vcf \
        -ERC GVCF

done

sbatch final_variant_calling.sh
sacct
``````
``````
# step-18 Joint Genotyping
# Merge VCFs
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17
for gvcf in 08_GATK/*_BR_Variant_raw.g.vcf; do
    sample=$(basename "$gvcf" _BR_Variant_raw.g.vcf)
    echo -e "${sample}\t${gvcf}"
done > 08_GATK/sample_map.txt

# count number of chromosomes
grep ">" 08_GATK/sweetgum_reference.fa

nano joint_genotyping.sh

#!/bin/bash
#SBATCH --job-name=joint_genotyping
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=48:00:00
#SBATCH --output=joint_genotyping_%j.out
#SBATCH --error=joint_genotyping_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

# Merge all GVCFs
gatk GenomicsDBImport \
        --genomicsdb-workspace-path 08_GATK/my_database \
        --intervals CM085217.1 \
        --intervals CM085218.1 \
        --intervals CM085219.1 \
        --intervals CM085220.1 \
        --intervals CM085221.1 \
        --intervals CM085222.1 \
        --intervals CM085223.1 \
        --intervals CM085224.1 \
        --intervals CM085225.1 \
        --intervals CM085226.1 \
        --intervals CM085227.1 \
        --intervals CM085228.1 \
        --intervals CM085229.1 \
        --intervals CM085230.1 \
        --intervals CM085231.1 \
        --intervals CM085232.1 \
        --sample-name-map 08_GATK/sample_map.txt

# Joint Genotyping
gatk GenotypeGVCFs \
        -R 08_GATK/sweetgum_reference.fa \
        -V gendb://08_GATK/my_database \
        -O 08_GATK/Final_All_sample.vcf

sbatch joint_genotyping.sh
sacct
``````
``````
# step-19 Re-extract SNPs and Indels

nano reextract_SNPs_and_INDELS.sh

#!/bin/bash
#SBATCH --job-name=reextract_SNPs_and_INDELS
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=10:00:00
#SBATCH --output=reextract_SNPs_and_INDELS_%j.out
#SBATCH --error=reextract_SNPs_and_INDELS_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

#Re-extract SNPs
gatk SelectVariants \
        -R 08_GATK/sweetgum_reference.fa \
        -V 08_GATK/Final_All_sample.vcf \
        -select-type SNP \
        -O 08_GATK/All_sample_final_SNP.vcf

#Re-extract INDELS
gatk SelectVariants \
        -R 08_GATK/sweetgum_reference.fa \
        -V 08_GATK/Final_All_sample.vcf \
        -select-type INDEL \
        -O 08_GATK/All_sample_final_INDEL.vcf

sbatch reextract_SNPs_and_INDELS.sh
sacct
``````
``````
# step-20 Re-filter SNPs and Indels

nano refilter_SNPs_and_INDELS.sh

#!/bin/bash
#SBATCH --job-name=refilter_SNPs_and_INDELS
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=10:00:00
#SBATCH --output=refilter_SNPs_and_INDELS_%j.out
#SBATCH --error=refilter_SNPs_and_INDELS_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

# Filter SNPs
gatk VariantFiltration \
        -R 08_GATK/sweetgum_reference.fa \
        -V 08_GATK/All_sample_final_SNP.vcf \
        -O 08_GATK/All_sample_final_SNP_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0"

# Filter Indels
gatk VariantFiltration \
        -R 08_GATK/sweetgum_reference.fa \
        -V 08_GATK/All_sample_final_INDEL.vcf \
        -O 08_GATK/All_sample_final_INDEL_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"

sbatch refilter_SNPs_and_INDELS.sh
sacct
``````
``````
# step-21 Filter VCF for Missing data and Minor Allele Frequency

nano filter_VCF_and_MAF.sh

#!/bin/bash
#SBATCH --job-name=filter_VCF_and_MAF
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=02:00:00
#SBATCH --output=filter_VCF_and_MAF_%j.out
#SBATCH --error=filter_VCF_and_MAF_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load BCFtools/1.21-GCC-13.3.0

bcftools view \
        -i 'F_MISSING<=0.5 && MAF>=0.05' \
        08_GATK/All_sample_final_SNP_filtered.vcf \
        -o 08_GATK/All_Sample_50_MAF_filtered.vcf

sbatch filter_VCF_and_MAF.sh
sacct
``````
``````
head -50 08_GATK/All_Sample_50_MAF_filtered.vcf
grep -v "^#" 08_GATK/All_Sample_50_MAF_filtered.vcf | wc -l

``````
``````
## PCA  ###

mkdir 09_PCA
module spider PLINK

nano PCA.sh

#!/bin/bash
#SBATCH --job-name=pca
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=2:00:00
#SBATCH --output=pca_%j.out
#SBATCH --error=pca_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load PLINK/2.0.0-a.6.20-gfbf-2024a

# Convert VCF to PLINK format
plink2 \
        --vcf 08_GATK/All_Sample_50_MAF_filtered.vcf \
        --make-bed \
        --allow-extra-chr \
        --set-all-var-ids @:# \
        --out 09_PCA/sweetgum_pca

# Run PCA
plink2 \
        --bfile 09_PCA/sweetgum_pca \
        --pca 10 \
        --allow-extra-chr \
        --out 09_PCA/sweetgum_pca

sbatch PCA.sh

sacct
``````
``````
module spider R

nano 09_PCA/plot_pca.R

# Read PCA output files
pca <- read.table("09_PCA/sweetgum_pca.eigenvec", header=TRUE, comment.char="")
eigenval <- read.table("09_PCA/sweetgum_pca.eigenval", header=FALSE)

colnames(pca)[1] <- "FID"

# Calculate variance explained
pve <- round(eigenval$V1/sum(eigenval$V1) * 100, 2)

# Plot PCA
png("09_PCA/sweetgum_PCA_plot.png", width=1200, height=900, type="cairo")

plot(pca$PC1, pca$PC2,
     xlab=paste0("PC1 (", pve[1], "%)"),
     ylab=paste0("PC2 (", pve[2], "%)"),
     main="PCA of Sweetgum GBS Variants",
     pch=19,
     col="blue",
     cex=1.2)


text(pca$PC1, pca$PC2, labels=pca$IID, cex=0.5, pos=3, col="black")

dev.off()
``````
``````
nano plot_PCA.sh

#!/bin/bash
#SBATCH --job-name=plot_pca
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=1:00:00
#SBATCH --output=plot_pca_%j.out
#SBATCH --error=plot_pca_%j.err
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

cd /work/pbgg8900/cn14111/Final_Project

module purge
module load R/4.5.1-gfbf-2025a

Rscript 09_PCA/plot_pca.R

sbatch plot_PCA.sh

sacct
``````

``````
scp cn14111@txfer.gacrc.uga.edu:/work/pbgg8900/cn14111/Final_Project/08_GATK/All_Sample_50_MAF_filtered.vcf .          
scp cn14111@txfer.gacrc.uga.edu:/work/pbgg8900/cn14111/Final_Project/09_PCA/sweetgum_PCA_plot.png .
``````