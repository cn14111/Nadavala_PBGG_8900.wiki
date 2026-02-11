``````
cd /work/pbgg8900/cn14111/
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
ls
``````
``````
nano script.sh
cat script.sh
``````
Blast batch script
``````
#!/bin/bash
#SBATCH --job-name=blastHW              # Job name (testBowtie2)
#SBATCH --partition=batch               # Partition name (batch, highmem, or gpu)
#SBATCH --ntasks=1                      # 1 task (process) for below commands
#SBATCH --cpus-per-task=4               # CPU core count per task, by default 1 CPU core per task
#SBATCH --mem=8G                        # Memory per node (8GB); by default using M as unit
#SBATCH --time=1:00:00                  # Time limit hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=blastHW_%j.out         # Standard output log, e.g., testBowtie2_12345.out
#SBATCH --mail-user=cn14111@uga.edu    # Where to send mail
#SBATCH --mail-type=END,FAIL            # Mail events (BEGIN, END, FAIL, ALL)

module load BLAST+
zebrafish="/work/pbgg8900/cn14111/zebrafish.1.protein.faa"
db="/work/pbgg8900/cn14111/zebrafish_db"
prot="/work/pbgg8900/instructor_data/mgProteome.fasta"
makeblastdb -in $zebrafish -dbtype prot -out $db
cp $prot .
blastp -query mgProteome.fasta -db $db -out result.out
``````
``````
sbatch script.sh
squeue -u cn14111
ls -l
``````
Diamond batch script
``````
nano diamond_script.sh
cat diamomd_script.sh
``````
``````
#!/bin/bash
#SBATCH --job-name=diamond              # Job name (testBowtie2)
#SBATCH --partition=batch               # Partition name (batch, highmem, or gpu)
#SBATCH --ntasks=1                      # 1 task (process) for below commands
#SBATCH --cpus-per-task=4               # CPU core count per task, by default 1 CPU core per task
#SBATCH --mem=8G                        # Memory per node (8GB); by default using M as unit
#SBATCH --time=1:00:00                  # Time limit hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=diamongHW_%j.out         # Standard output log, e.g., testBowtie2_12345.out
#SBATCH --mail-user=cn14111@uga.edu    # Where to send mail
#SBATCH --mail-type=END,FAIL            # Mail events (BEGIN, END, FAIL, ALL)

module load DIAMOND

zf="/work/pbgg8900/cn14111/zebrafish.1.protein.faa"
db="/work/pbgg8900/cn14111/zebrafish_diamond"
prot="/work/pbgg8900/instructor_data/mgProteome.fasta"

diamond makedb --in $zf -d $db

cp $prot.

diamond blastp -q mgProteome.fasta -d $db -o diamond_results.out

``````
``````
sbatch diamond_script.sh
squeue -u cn14111
ls -l
``````
