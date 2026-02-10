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
cn14111@teach-sub1 ~$ cd /work/pbgg8900/cn14111
cn14111@teach-sub1 cn14111$ pwd
/work/pbgg8900/cn14111
cn14111@teach-sub1 cn14111$ mkdir Exercise_1
cn14111@teach-sub1 cn14111$ ls
Exercise_1
cn14111@teach-sub1 cn14111$ ls
Exercise_1
cn14111@teach-sub1 cn14111$ cd /work/pbgg8900/cn14111/Exercise_1
cn14111@teach-sub1 Exercise_1$ ls
Fasta_1.txt.txt  Fasta_2.txt.txt
cn14111@teach-sub1 Exercise_1$ nano script.sh
cn14111@teach-sub1 Exercise_1$ ls
Fasta_1.txt.txt  Fasta_2.txt.txt  script.sh
cn14111@teach-sub1 Exercise_1$ ls -l
total 10
-rwx------ 1 cn14111 pbgg8900_class 841 Feb  8 20:12 Fasta_1.txt.txt
-rwx------ 1 cn14111 pbgg8900_class 823 Feb  8 20:12 Fasta_2.txt.txt
-rw-r--r-- 1 cn14111 pbgg8900_class  56 Feb  8 20:20 script.sh
cn14111@teach-sub1 Exercise_1$ pwd
/work/pbgg8900/cn14111/Exercise_1
cn14111@teach-sub1 Exercise_1$ chmod 777 Fasta_1.txt.txt Fasta_2.txt.txt
cn14111@teach-sub1 Exercise_1$ pwd
/work/pbgg8900/cn14111/Exercise_1
cn14111@teach-sub1 Exercise_1$ bash script.sh
11
4
cn14111@teach-sub1 Exercise_1$ ls
Fasta_1.txt.txt  Fasta_2.txt.txt  script.sh
cn14111@teach-sub1 Exercise_1$ less Fasta_1.txt.txt

