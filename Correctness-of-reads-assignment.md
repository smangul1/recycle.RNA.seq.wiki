# Internal

```
/u/home/s/serghei/scratch/rop_review/
```

# Simulation setup

We performed additional analysis based on simulated and experimental data to show the correctness of reads assignment into the categories. 

We have simulated a RNA-Seq mixture composed of 100bp human transcrptomics reads (including low-quality reads); repeat reads, NCL reads, immune reads and microbial reads. 

## Simulate human transcriptomics reads 

Human transcriptomics reads were downloaded from  [http://bioinf.itmat.upenn.edu/BEERS/bp1/index.php](http://bioinf.itmat.upenn.edu/BEERS/bp1/index.php) (human_t3r1.tar.bz2).

Details on how the human transcriptomics reads are provided in the original paper:  Baruzzo, Giacomo, et al. "Simulation-based comprehensive benchmarking of RNA-seq aligners." Nature methods 14.2 (2017): 135-139. 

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


