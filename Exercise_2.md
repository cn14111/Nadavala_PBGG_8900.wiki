``````
cd /work/pbgg8900/cn14111/
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
ls
nano script.sh
module load BLAST+
zebrafish="/work/pbgg8900/cn14111/zebrafish.1.protein.faa"
db="/work/pbgg8900/cn14111/zebrafish_db"
prot="/work/pbgg8900/instructor_data/mgProteome.fasta"
makeblastdb -in $zebrafish -dbtype prot -out $db
cp $prot .
blastp -query mgProteome.fasta -db $db -out result.out


``````