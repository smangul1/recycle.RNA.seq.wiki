# Data 

20 SRA samples were randomly selected. 

Comand used to download samples:

```
while  read line; do echo "/u/home/h/harryyan//sratoolkit/bin/fastq-dump --split-3  ${line}">run_${line}.sh; done<samples_20_sra_v2.txt 
```


# Internal use

```
Sra files are downlaoding here
/u/home/s/shahar/scratch/SRA_ROP_aligners```


