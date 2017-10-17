


# Download via wget 

```
wget ftp://ftp-trace.ncbi.nih.gov/sra/sra-instant/reads/ByRun/sra/SRR/SRR370/SRR3703207/SRR3703207.sra
```

## Convert to fasta

```
/u/home/h/harryyan//sratoolkit/bin/fastq-dump --split-3 SRR3703207.sra
```




# Tets novoalign

```
while read line;do echo "~/collab/code/rop-project/benchmark_RNASeq_aligners/code/run.Novoalign.sh /u/home/s/serghei/scratch/rop_review/SRA_ROP_aligners/data/${line}_1.fastq /u/home/s/serghei/scratch/rop_review/SRA_ROP_aligners/data/${line}_2.fastq $PWD/${line}_Novoalign">run_${line}.sh;done<samples.txt

/u/home/s/serghei/scratch/rop_review/SRA_ROP_aligners

```


# Data 

15 SRA samples were randomly selected. 

Comand used to download samples:

```
while  read line; do echo "/u/home/h/harryyan//sratoolkit/bin/fastq-dump --split-3  ${line}">run_${line}.sh; done<samples_15.txt 
```

```
samples_15.txt

SRR1003825
SRR1026886
SRR1026986
SRR1029602
SRR1032983
SRR1033084
SRR1033184
SRR1033284
SRR1036078
SRR1042583
SRR1047817
SRR1060772
SRR1164835
SRR1175191
SRR1177742
```


# Internal use

```
Sra files are downlaoding here
/u/home/s/shahar/scratch/SRA_ROP_aligners```


