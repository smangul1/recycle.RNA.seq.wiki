# Internal

```
/u/home/s/serghei/scratch/rop_review/
```

# Simulation setup

We performed additional analysis based on simulated and experimental data to show the correctness of reads assignment into the categories. 





We have simulated a RNA-Seq mixture composed of 100bp human transcrptomics reads (including low-quality reads); repeat reads, NCL reads, immune reads and microbial reads. 

## Simulate human transcriptomics reads 

We first obtain the sequences of the transcripts using the following command:

```
 gffread genes.gtf -g genome.fa -w isoforms_GRCh37_Ensembl.fasta
gffread ~/project/Homo_sapiens/Ensembl/Homo_sapiens.GRCh38.79.gtf -g ~/project/Homo_sapiens/igenomes/genome.fa -w isoforms_GRCh38_Ensembl.fasta
```



Human transcriptomics reads were simulated from known isoforms using the following command:

```
wgsim -r 0.01 -e 0.01 -1 100 -2 100 -A 0 -N 10000 isoforms_GRCh37_Ensembl.fasta reads_TR_1.fastq reads_TR_2.fastq >log 2>log2
```

## Simulate repeat reads 

We have used [wgsim](https://github.com/lh3/wgsim) simulator to simulate reads from repbase database of repeat elements

```
wgsim -r 0.01 -e 0.01 -1 100 -2 100 -A 0 -N 500 repbase.fa repeats_500_1.fastq repeats_500_2.fastq
```

## Simulate NCL reads

We have simulated 100 NCL transcripts using [FUSIM](http://aebruno.github.io/fusim/manual.html). 

```
java -jar /u/home/s/serghei/project/code/fusim-0.2.2/fusim.jar      --gene-model=/u/home/s/serghei/project/code/fusim-0.2.2/refFlat.txt      --fusions=100      --reference=/u/home/s/serghei/project/code/fusim-0.2.2/hg19.fa      --fasta-output=fusions.fasta      --text-output=fusions.txt
```

We simulated 500 reads from NCL transcripts 

```
wgsim -r 0.01 -e 0.01 -1 100 -2 100 -A 0 -N 500 fusions.fasta NCL_1.fastq NCL_2.fastq
```

## Simulate immune reads

We simulated immune reads from recombined B and T cell receptor transcripts, as described [here](https://www.biorxiv.org/content/early/2017/03/25/089235)

Number of reads for IGH 19,109 2x100bp reads
Number of reads for TCRA 71,564 2x100bp reads



```
IGH_sim_rl_100_cov_32_1.fastq  TCRA_sim_rl_100_cov_32_1.fastq
IGH_sim_rl_100_cov_32_2.fastq  TCRA_sim_rl_100_cov_32_2.fastq
```


Select 250 reads from each chain

```
head -n 1000 IGH_sim_rl_100_cov_32_1.fastq >IGH_sim_rl_100_cov_32_reads_250_1.fastq
head -n 1000 IGH_sim_rl_100_cov_32_2.fastq >IGH_sim_rl_100_cov_32_reads_250_2.fastq 
head -n 1000 TCRA_sim_rl_100_cov_32_1.fastq >TCRA_sim_rl_100_cov_32_reads_250_1.fastq
head -n 1000 TCRA_sim_rl_100_cov_32_2.fastq >TCRA_sim_rl_100_cov_32_reads_250_2.fastq
```


## Simulate microbiome reads


Simulate 250 reads from viruses

```
wgsim -r 0.01 -e 0.01 -1 100 -2 100 -A 0 -N 500 ~/project/Viruses/viruses.fa  virus_1.fastq virus_2.fastq >log
head -n 1000 virus_1.fastq >virus_1.fastq2
mv   virus_1.fastq2 virus_1.fastq
```

Simulate 250 reads from bacteria

```
wgsim -r 0.01 -e 0.01 -1 100 -2 100 -A 0 -N 5000  ~/project/Bacteria/bacteria.fa bacteria_5000_1.fastq bacteria_5000_2.fastq  >log_bacteria.txt
head -n 1000 bacteria_5000_1.fastq >bacteria_1.fastq
head -n 1000 bacteria_5000_2.fastq >bacteria_2.fastq 
```

# Merge reads


```
cat */*1.fastq >reads_mixture_1.fastq
cat */*2.fastq >reads_mixture_2.fastq
```


```

   1000 simulated_immune/IGH_sim_rl_100_cov_32_reads_250_1.fastq
   1000 simulated_immune/IGH_sim_rl_100_cov_32_reads_250_2.fastq
   1000 simulated_immune/TCRA_sim_rl_100_cov_32_reads_250_1.fastq
   1000 simulated_immune/TCRA_sim_rl_100_cov_32_reads_250_2.fastq
   1000 simulated_microbiome/bacteria_1.fastq
   1000 simulated_microbiome/bacteria_2.fastq
   1000 simulated_microbiome/virus_1.fastq
   1000 simulated_microbiome/virus_2.fastq
   1976 simulated_NCL_reads/NCL_1.fastq
   1976 simulated_NCL_reads/NCL_2.fastq
   1372 simulated_repeat_reads/repeats_500_1.fastq
   1372 simulated_repeat_reads/repeats_500_2.fastq
  40000 simulated_transcriptomics_reads/reads_TR_1.fastq
  40000 simulated_transcriptomics_reads/reads_TR_2.fastq
```

## Add prefix for each read

```
sed 's/@/@transcriptomics_/' reads_GRCh38_TR_2.fastq >reads_GRCh38_TR_2.fastqnew
```

