```

/u/home/s/serghei/scratch/rop_review/SRA_ROP_aligners
python prepare.py
ls run*sh | awk '{i+=1;print "qsub -cwd -V -N map"i" -l h_data=32G,time=24:00:00 "$1}' >all.sh
```