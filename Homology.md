```
python ~/collab/code/miCoP/code/NonoverlappingSeedGenerator.py /u/home/s/serghei/scratch/homology/genome.genomic.fna >human_30bp.txt
awk '{i+=1;print ">"i"\n"$1}' human_30bp.txt >human_30bp.fasta
```