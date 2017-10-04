# Data 

20 SRA samples were randomly selected. 

Comand used to download samples:

```
while  read line; do echo "/u/home/h/harryyan//sratoolkit/bin/fastq-dump --split-3  ${line}">run_${line}.sh; done<samples_20_sra_v2.txt 
```


# Internal use

```
/u/home/s/serghei/scratch/rop_review/SRA_ROP_aligners
```

