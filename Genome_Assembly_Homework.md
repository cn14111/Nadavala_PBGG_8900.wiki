``````
cd /scratch/cn14111
ls -l
cd Rose_Genome_Assembly/
ls -l
cd Raw_Data/
ls -l
cd Hi-C_Data/
pwd
cd ..
cd Analysis/
ls -l
cd 01_Hifiasm/
ln -s /scratch/cn14111/Rose_Genome_Assembly/Raw_Data/Hi-C_Data .
ln -s /scratch/cn14111/Rose_Genome_Assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_1.fastq .
ln -s /scratch/cn14111/Rose_Genome_Assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_2.fastq .
ls
``````
``````
# With Hi-C data

nano with_Hi-C.sh

#!/bin/bash
#SBATCH --job-name=With_Hi-C_data
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G                       
#SBATCH --time=1:00:00                  
#SBATCH --output=With_Hi-C_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL

ml hifiasm/0.25.0
hifiasm -o Hifiasm_output_Hi-C --hg-size 50m --h1  subset_SRR29288224_1.fastq --h2 subset_SRR29288224_2.fastq subset_SRR29286022.fastq

sbatch With_Hi-C.sh

sacct
``````
``````
# convert gfa to fasta
awk '/^S/{print ">"$2;print $3}' Hifiasm_output_Hi-C.hic.p_ctg.gfa > Hifiasm_output_Hi-C.hic.p_ctg.fasta
``````
``````
# check whether fasta is empty or not
ls -lh Hifiasm_output_Hi-C.hic.p_ctg.fasta
head Hifiasm_output_Hi-C.hic.p_ctg.fasta
``````
``````
# Assess the assembly statistics
nano Hifiasm_Hi-C.sh

#!/bin/bash
#SBATCH --job-name=With_Hi-C_data
#SBATCH --partition=batch               
#SBATCH --ntasks=1                      
#SBATCH --cpus-per-task=8               
#SBATCH --mem=32G                       
#SBATCH --time=1:00:00                  
#SBATCH --output=With_Hi-C_%j.out
#SBATCH --mail-user=cn14111@uga.edu
#SBATCH --mail-type=END,FAIL


ml BBMap/39.19-GCC-13.3.0
stats.sh Hifiasm_output_Hi-C.hic.p_ctg.fasta > Hifiasm_output_Hi-C.hic.p_ctg.stats.txt

sbatch Hifiasm_Hi-C.sh

sacct
``````
``````
less Hifiasm_output_Hi-C.hic.p_ctg.stats.txt

``````
``````
# Without Hi-C data

A       C       G       T       N       IUPAC   Other   GC      GC_stdev
0.2999  0.1994  0.1987  0.3020  0.0000  0.0000  0.0000  0.3981  0.0331

Main genome scaffold total:             36
Main genome contig total:               36
Main genome scaffold sequence total:    1.935 Mb
Main genome contig sequence total:      1.935 Mb        0.000% gap
Main genome scaffold N/L50:             12/49.088 Kbp
Main genome contig N/L50:               12/49.088 Kbp
Main genome scaffold N/L90:             30/35.916 Kbp
Main genome contig N/L90:               30/35.916 Kbp
Max scaffold length:                    299.379 Kbp
Max contig length:                      299.379 Kbp
Number of scaffolds > 50 KB:            11
% main genome in scaffolds > 50 KB:     49.78%


Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                     36              36       1,934,956       1,934,956   100.00%
 25 Kbp                     36              36       1,934,956       1,934,956   100.00%
 50 Kbp                     11              11         963,231         963,231   100.00%
100 Kbp                      2               2         432,666         432,666   100.00%
250 Kbp                      1               1         299,379         299,379   100.00%

``````
``````
# With Hi-C data

A       C       G       T       N       IUPAC   Other   GC      GC_stdev
0.2966  0.2013  0.2021  0.2999  0.0000  0.0000  0.0000  0.4034  0.0374

Main genome scaffold total:             19
Main genome contig total:               19
Main genome scaffold sequence total:    1.192 Mb
Main genome contig sequence total:      1.192 Mb        0.000% gap
Main genome scaffold N/L50:             5/63.808 Kbp
Main genome contig N/L50:               5/63.808 Kbp
Main genome scaffold N/L90:             16/35.65 Kbp
Main genome contig N/L90:               16/35.65 Kbp
Max scaffold length:                    299.379 Kbp
Max contig length:                      299.379 Kbp
Number of scaffolds > 50 KB:            7
% main genome in scaffolds > 50 KB:     61.73%


Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                     19              19       1,192,259       1,192,259   100.00%
 25 Kbp                     19              19       1,192,259       1,192,259   100.00%
 50 Kbp                      7               7         736,014         736,014   100.00%
100 Kbp                      2               2         432,666         432,666   100.00%
250 Kbp                      1               1         299,379         299,379   100.00%

``````
``````
# Comparison between Without Hi-C data and With Hi-C data

The genome assembly results show some differences between the assembly generated without Hi-C data and the assembly generated with Hi-C data.

In the without Hi-C assembly, there were 36 contigs with a total genome size of about 1.935 Mb. There were also 11 scaffolds larger than 50 kbp, representing about 49.78% of the genome.

With Hi-C assembly, there were 19 contigs with a total genome size of about 1.192 Mb. About 61.73% of the genome is in scaffolds larger than 50 Kbp, which is higher than the assembly without Hi-C.

Overall, the assembly generated with Hi-C data produced fewer contigs and a higher N50 value, indicating a more contiguous and improved genome assembly compared to the assembly without Hi-C.

``````

