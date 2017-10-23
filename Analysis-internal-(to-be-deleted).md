# Map new simulated reads onto genome using all aligners

```
python ~/collab/code/cmd/mapping_RNASeq/prepare.py tools.txt samples.txt /u/home/s/serghei/scratch/rop_review/simulated_new/data/
/u/home/s/serghei/scratch/rop_review/simulated_new
```

# Upload simulated data online

- todo


# Real data

```

/u/home/s/serghei/scratch/rop_review/SRA_ROP_aligners
python prepare.py
ls run*sh | awk '{i+=1;print "qsub -cwd -V -N map"i" -l h_data=32G,time=24:00:00 "$1}' >all.sh
```