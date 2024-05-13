1. Make new directory
```
mkdir Syri
cd Syri
```

2. Link the fasta files in the current directory
```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/*.fa .
```

3. Align the two fasta sequences
```
spack load minimap2
minimap2 -ax asm5 -t 5 hap1_subset_9.fa hap1_subset_9.fa > hap1-vs-hap2.sam
```

4. convert SAM to BAM
```
spack load /r67sol
samtools view -b -@ 1 hap1-vs-hap2.sam > Dogwood_hap1-vs-hap2_Chr9.bam

# Delete the SAM file to save space

rm hap1-vs-hap2.sam
```

5. Running SyRi on BAM file
```
singularity exec -B $PWD /sphinx_local/images/syri_1.6.3--py38hdbdd923_2.sif syri -c Dogwood_hap1-vs-hap2_Chr9.bam -r hap1_subset_9.fa -q hap2_subset_9.fa -F B --cigar --nc 3
```

6. make a text file to name Fasta files
```
nano genomes.txt
```

"Genome.txt" file format
```
hap1_subset_9.fa        Hap1_Chr09
hap2_subset_9.fa        Hap2_Chr09
```

7. Plot Figure with plotsr
```
#Install plotsr with conda
conda create -n plotsr
conda activate plotsr
conda install bioconda::plotsr

#Run Plotsr
plotsr --sr syri.out --genomes genomes.txt -o ChBrave_chr9-vs-K2_chr9.png -H 8 -W 10 -d 300

conda deactivate
```
