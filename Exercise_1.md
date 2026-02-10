``````
cd /work/pbgg8900/cn14111
mkdir Exercise_1
ls
cd /work/pbgg8900/cn14111/Exercise_1

``````
``````
cd Desktop/PBGG8900
scp Fasta_1.txt.txt Fasta_2.txt.txt cn14111@txfer.gacrc.uga.edu:/work/pbgg8900/cn14111/Exercise_1

``````
``````
cd /work/pbgg8900/cn14111/Exercise_1
ls
nano script.sh
grep -c ">" Fasta_1.txt.txt
grep -c ">" Fasta_2.txt.txt

ls
ls -l
pwd
chmod 777 Fasta_1.txt.txt Fasta_2.txt.txt
bash script.sh

``````