``````
cd /work/pbgg8900/cn14111

cd Commandline2

ls -l

module spider SRA Toolkit

module load SRA-Toolkit/3.2.0-gompi-2024a

prefetch SRR7774156

cd SRR7774156

fasterq-dump --split-files SRR7774156.sra

nano fastqc.sh

cat fastqc.sh
#!/bin/bash
#SBATCH --job-name=fastqc
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=8G
#SBATCH --time=1:00:00
#SBATCH --output=fastqc_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

module load FastQC/0.12.1-Java-11

mkdir -p results

fastqc -o results SRR7774156_1.fastq

sbatch fastqc.sh

ls -lh

squeue -u cn14111

cat fastqc_*.out

nano fastqc_2.sh

#!/bin/bash
#SBATCH --job-name=fastqc_2
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=8G
#SBATCH --time=1:00:00
#SBATCH --output=fastqc_2_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL


module load FastQC/0.12.1-Java-11

mkdir -p results

fastqc -o results SRR7774156_2.fastq

sbatch fastqc_2.sh

ls -lh

squeue -u cn14111

ls -lh results

pwd
/work/pbgg8900/cn14111/Commandline2/SRR7774156

``````
``````
cd Desktop/PBGG8900

scp cn14111@txfer.gacrc.uga.edu:/work/pbgg8900/cn14111/Commandline2/SRR7774156/results/*fastqc.html .

``````