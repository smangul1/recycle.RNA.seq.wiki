# Map simulated reads with default and tuned

```
/u/home/s/serghei/scratch_flash/mapping_simulation
```



# Number unmapped reads SRA
```
awk '{print $1/4,$2}' number_reads.txt | grep -v total | sed 's/results\///' | sed 's/_1_unmapped.fastq//' | sed 's/_/,/' | awk '{print $1","$2}' >number_reads2.txt
```


# Map new simulated reads onto genome using all aligners

```
python ~/collab/code/rop-project/benchmark_RNASeq_aligners/code/prepare.py tools.txt samples.txt /u/home/s/serghei/scratch/rop_review/simulated_bams/data/
ls run*sh | awk '{i+=1;print "qsub  -cwd -V -N map"i" -l h_data=8G,time=04:00:00 "$1}' >all.sh
/u/home/s/serghei/scratch/rop_review/simulated_bams
```

# Upload simulated data online

- todo


# Real data

```

/u/home/s/serghei/scratch/rop_review/SRA_ROP_aligners
python ~/collab/code/cmd/mapping_RNASeq/prepare.py tools.txt samples.txt /u/home/s/serghei/scratch/rop_review/SRA_ROP_aligners/new/data/
ls run*sh | awk '{i+=1;print "qsub -cwd -V -N map"i" -l h_data=16G,time=24:00:00 "$1}' >all.sh
```


- tuned 

```
/u/home/s/serghei/scratch/rop_review/SRA_ROP_aligners/new

```