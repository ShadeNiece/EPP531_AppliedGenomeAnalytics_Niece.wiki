### Background
We are running BRAKER3 to perform genome annotation on the Redbud (Cercis canadensis) genome.


### Working directory
```
/pickett_sphinx/projects/EPP531_AGA/niece/redbud_braker
```

### Input files for BRAKER3 (I copied Lav's files).
```
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Ragtag_Salsa_Hap2.masked.fasta .
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Hap1-rna_Aligned.sortedByCoord.out.bam .
```

### Download the [orthoDB](https://academic.oup.com/nar/article/51/D1/D445/6814468) protein database for plants.
```
wget https://bioinf.uni-greifswald.de/bioinf/partitioned_odb11/Viridiplantae.fa.gz
```

Unzip the database
```
gunzip Viridiplantae.fa.gz
```

### Set the path for BRAKER3 and AUGUSTUS config files.
```
export BRAKER_SIF=/sphinx_local/images/braker3_latest.sif
export AUGUSTUS_CONFIG_PATH=/home/lwy647/miniconda3/envs/busco/config
echo $AUGUSTUS_CONFIG_PATH
```

### Set path for AUGUSTUS config file in singularity interactive shell.
```
singularity shell -B $PWD $BRAKER_SIF
export AUGUSTUS_CONFIG_PATH=/home/lwy647/miniconda3/envs/busco/config
echo $AUGUSTUS_CONFIG_PATH
```

Exit the interactive shell by typing Ctrl + D


### Make a new directory for BRAKER3 to run in.
```
mkdir braker_hap2
```

### Make nano script to run BRAKER3
```
nano run_braker3.sh

singularity exec -B $PWD /sphinx_local/images/braker3_latest.sif braker.pl --genome=Redbud_Ragtag_Salsa_Hap2.masked.fasta \
--bam=Redbud_Hap1-rna_Aligned.sortedByCoord.out.bam \
--prot_seq=Viridiplantae.fa \
--workingdir=braker_hap2 \
--threads 5 \
--useexisting \
--gff3 \
--AUGUSTUS_CONFIG_PATH $AUGUSTUS_CONFIG_PATH \
--species=Ccanadensis
```

### Run BRAKER3
```
screen -S run_braker
bash run_braker3.sh
```

### Check the stats on gff3 file.
```
cat braker.gff3 | awk '{a[$3]++}END{for(k in a){print k,a[k]}}'
```
```
mRNA 25375
exon 125433
CDS 125433
intron 100058
gene 21716
start_codon 25360
stop_codon 25369
```

### Run BUSCO on the protein fasta file.
The protein.fa file is located here:
```
/pickett_sphinx/projects/EPP531_AGA/niece/redbud_braker/braker_hap2/braker.aa
```
Run BUSCO on the protein fasta file:
```
singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco -i braker.aa -m proteins -l embryophyta -c 5 -o busco_results
```
