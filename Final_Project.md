``````
cd /work/pbgg8900/cn14111
mkdir Final_project
cd Final_project
``````

``````
mkdir 06_reference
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