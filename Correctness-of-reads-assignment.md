# Simulation setup

We performed additional analysis based on simulated and experimental data to show the correctness of reads assignment into the categories. 

We have simulated a RNA-Seq mixture composed of human transcrptomics reads (including low-quality reads); repeat reads, NCL reads, immune reads and microbial reads. 

## Simulate human transcriptomics reads 

Human transcriptomics reads were downloaded from  [http://bioinf.itmat.upenn.edu/BEERS/bp1/index.php](http://bioinf.itmat.upenn.edu/BEERS/bp1/index.php) (human_t3r1.tar.bz2).

Details on how the human transcriptomics reads are provided in the original paper:  Baruzzo, Giacomo, et al. "Simulation-based comprehensive benchmarking of RNA-seq aligners." Nature methods 14.2 (2017): 135-139. 

## Simulate repeat reads 

We have used [wgsim](https://github.com/lh3/wgsim) simulator to simulate reads from repbase database of repeat elements

```
wgsim -r 0.01 -e 0.01 -1 100 -2 100 -A 0 -N 500 repbase.fa repeats_500_1.fastq repeats_500_2.fastq
```


