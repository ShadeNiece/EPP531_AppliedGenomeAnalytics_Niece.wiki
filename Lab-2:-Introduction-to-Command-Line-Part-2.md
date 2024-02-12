### 1. Download the Arabidopsis genome
```
wget https://www.arabidopsis.org/download_files/Genes/TAIR10_genome_release/TAIR10_chromosome_files/TAIR10_chr_all.fas.gz
```
This downloaded TAIR10_chr_all.fas.gz

### 2. Unzip/decompress the file
```
gunzip TAIR10_chr_all.fas.gz
```
The file looks like this now: TAIR10_chr_all.fas

### 3. Look at the genome
```
less TAIR10_chr_all.fas
```

### 4. Count the number of chromosomes
```
grep ">" TAIR10_chr_all.fas
```
7 total chromosomes, but 5 nuclear, 1 chloroplast, and 1 mitochondrial

### 5. Download the protein sequences
```
wget https://www.arabidopsis.org/download_files/Sequences/Araport11_blastsets/Araport11_pep_20220914.gz
```

Unzip the file
```
gunzip Araport11_pep_20220914.gz
```

Look into the file
```
less Araport11_pep_20220914
```

Count the number of protein sequences
```
grep ">" Araport11_pep_20220914 | wc -l
```
48274

## Introduction to BLAST
### 6. Load the BLAST program
```
spack list blast
```
blast-legacy, blast2go, graphblast, ncbi-magicblast, samblaster, blast-plus, clblast, libblastrampoline, ncbi-rmblastn

```
spack load blast-plus
```

### Download the Zebrafish protein sequences
```
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
```

Unzip file
```
gunzip zebrafish.1.protein.faa.gz
```

Look into the file
```
less zebrafish.1.protein.faa
```

Count the number of protein sequences
```
grep ">" zebrafish.1.protein.faa | wc -l
```
53088

### 7. Make a database for BLAST
```
makeblastdb -in zebrafish.1.protein.faa -dbtype prot
```

### 8. Run BLAST to compare "mgProteome.fasta" peptide sequence to Zebrafish database
```
blastp -query ../Commandline_Lab/data/mgProteome.fasta -db zebrafish.1.protein.faa -out zebra_vs_mg.txt
```

### 9. Discuss the results
* You want highest bit score (40 is minimum) and lowest E-value (probability that the alignment is random). The higher the bit score and lower the E-value, the higher sequence similarity between the query sequence and the the database sequence.
```
nano zebra_vs_mg.txt
```
Here is an example of the output:
<img width="635" alt="image" src="https://github.com/ShadeNiece/Niece_EPP531_AppliedGenomeAnalytics/assets/115371111/e83969d5-bf3e-4655-9dcb-5aa0fb2299d0">


### 10. Run the same commands using the program, "Diamond" with Zebrafish and Arabidopsis
```
mkdir diamond
cd diamond
spack list diamond
```
