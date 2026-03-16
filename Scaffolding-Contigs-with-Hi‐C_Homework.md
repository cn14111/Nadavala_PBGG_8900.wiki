``````
cd /scratch/cn14111/Rose_Genome_Assembly/
ls -l

cd Analysis/
ls -l

cd 01_Hifiasm/
awk '/^S/{print ">"$2"\n"$3}' Hifiasm_output.bp.hap1.p_ctg.gfa > Hifiasm_output.bp.hap1.p_ctg.fasta
awk '/^S/{print ">"$2"\n"$3}' Hifiasm_output.bp.hap2.p_ctg.gfa > Hifiasm_output.bp.hap2.p_ctg.fasta

cd ..

cd 02_Juicer/
ls -l
cd Primary/

cd references/
cp /scratch/cn14111/Rose_Genome_Assembly/Analysis/01_Hifiasm/Hifiasm_output.bp.hap1.p_ctg.fasta .
cp /scratch/cn14111/Rose_Genome_Assembly/Analysis/01_Hifiasm/Hifiasm_output.bp.hap2.p_ctg.fasta .

ml BWA/0.7.18-GCCcore-13.3.0
bwa index Hifiasm_output.bp.hap1.p_ctg.fasta
bwa index Hifiasm_output.bp.hap2.p_ctg.fasta
cd ..

cd restriction_sites/
ml Python/3.12.3-GCCcore-13.3.0

python /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/misc/generate_site_positions.py DpnII Hifiasm_output.bp.hap1.p_ctg ../references/Hifiasm_output.bp.hap1.p_ctg.fasta
awk 'BEGIN{OFS="\t"}{print $1, $NF}' Hifiasm_output.bp.hap1.p_ctg_DpnII.txt > Hifiasm_output.bp.hap1.p_ctg_DpnII.chrom.sizes

python /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/misc/generate_site_positions.py DpnII Hifiasm_output.bp.hap2.p_ctg ../references/Hifiasm_output.bp.hap2.p_ctg.fasta
awk 'BEGIN{OFS="\t"}{print $1, $NF}' Hifiasm_output.bp.hap2.p_ctg_DpnII.txt > Hifiasm_output.bp.hap2.p_ctg_DpnII.chrom.sizes

cd ..

cd fastq/
ls
## If Hi-C files are not present then copy the files from instructor_data,
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Hi-C_Data/subset*.fastq .

# Rename the files
mv subset_SRR29288224_1.fastq subset_SRR29288224_R1.fastq
mv subset_SRR29288224_2.fastq subset_SRR29288224_R2.fastq

cd ..

cd Primary/

## Renamed the aligned and splits folders because if the aligned and split folders exist, the batch script fails (stops) because it prevents overwriting existing results.

mv aligned aligned_1
mv splits splits splits_1

nano Juicer_Hap1.sh 

#!/bin/bash
#SBATCH --job-name=Juicer_Hap1
#SBATCH --partition=batch               # Partition name (batch, highmem, or gpu)
#SBATCH --ntasks=1                      # 1 task (process) for below commands
#SBATCH --cpus-per-task=8               # CPU core count per task, by default 1 CPU core per task
#SBATCH --mem=32G                       # Memory per node (8GB); by default using M as unit
#SBATCH --time=1:00:00                  # Time limit hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=Juicer_Hap1%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

ml Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9

juicer.sh \
        -g Hifiasm_output.bp.hap1.p_ctg \
        -D /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/CPU/ \
        -z ./references/Hifiasm_output.bp.hap1.p_ctg.fasta \
        -p ./restriction_sites/Hifiasm_output.bp.hap1.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/Hifiasm_output.bp.hap1.p_ctg_DpnII.txt


sbatch Juicer_Hap1.sh

sacct

mv aligned aligned_Hap1
mv splits splits splits_Hap1

nano Juicer_Hap2.sh

#!/bin/bash
#SBATCH --job-name=Juicer_Hap2
#SBATCH --partition=batch               # Partition name (batch, highmem, or gpu)
#SBATCH --ntasks=1                      # 1 task (process) for below commands
#SBATCH --cpus-per-task=8               # CPU core count per task, by default 1 CPU core per task
#SBATCH --mem=32G                       # Memory per node (8GB); by default using M as unit
#SBATCH --time=1:00:00                  # Time limit hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=Juicer_Hap2%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

ml Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9

juicer.sh \
        -g Hifiasm_output.bp.hap2.p_ctg \
        -D /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/CPU/ \
        -z ./references/Hifiasm_output.bp.hap2.p_ctg.fasta \
        -p ./restriction_sites/Hifiasm_output.bp.hap2.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/Hifiasm_output.bp.hap2.p_ctg_DpnII.txt

sbatch Juicer_Hap2.sh

sacct

mv aligned aligned_Hap2
mv splits splits splits_Hap2

ls -l

cd aligned_Hap1/
ls 
# Has inter.hic , merged_nodups.txt

cd aligned_Hap2/
ls 
# Has inter.hic , merged_nodups.txt

# transfer those files to local computer
cd Desktop/PBGG8900

scp cn14111@txfer.gacrc.uga.edu:/scratch/cn14111/Rose_Genome_Assembly/Analysis/02_Juicer/Primary/aligned_Hap1/inter.hic .
scp cn14111@txfer.gacrc.uga.edu:/scratch/cn14111/Rose_Genome_Assembly/Analysis/02_Juicer/Primary/aligned_Hap1/merged_nodups.txt .

scp cn14111@txfer.gacrc.uga.edu:/scratch/cn14111/Rose_Genome_Assembly/Analysis/02_Juicer/Primary/aligned_Hap2/inter.hic .
scp cn14111@txfer.gacrc.uga.edu:/scratch/cn14111/Rose_Genome_Assembly/Analysis/02_Juicer/Primary/aligned_Hap2/merged_nodups.txt .

``````