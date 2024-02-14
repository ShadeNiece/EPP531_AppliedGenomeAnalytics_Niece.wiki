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
1. I'm making a new directory to hold all the diamond output separately
```
mkdir diamond
cd diamond
```

2. Check what diamond versions exist and load
```
spack list diamond
spack load diamond@2.0.4
```

3. Check that diamond is properly loaded by typing the help command
```
diamond help
```

4. Make a Diamond protein database (I referenced [Diamond's documentation](https://github.com/bbuchfink/diamond/wiki) to see what the specific flags were)
```
diamond makedb --in ../zebrafish.1.protein.faa --db zebrafish_prot_db
```

5. Run Diamond using blastp to compare the "Araport11_pep_20220914" peptide sequences to the Zebrafish database
```
diamond blastp --db zebrafish_prot_db.dmnd --query ../Araport11_pep_20220914 --threads 10 --out diamond_zebra_vs_arabidopsis.txt
```
* This gave the following error: "Error: Error reading input stream at line 333236: Invalid character ( ) in sequence"
* It appears that there is something wrong with this sequence so lets look

6. Look into line 333326 to see what's throwing the error above.
```
cd ../
head -n 333236 Araport11_pep_20220914 | tail -n 1
```
The sequence looks like this:

"MDLIKYFTFSMIIFILGIWGILLNRRNILIMLMSIELMLLAVNL NFLVFSVSLDDMMGQVFALLVLTVAAAESAIGLAIFVITFRVRGTIAVEFINSIQG"

* It looks like there's a space in the middle of the sequence that may just need to be removed. Let's try that.

7. Use nano to edit the sequence at line 333326 and remove the space.
```
nano run_Araport11_pep_20220914_correction.sh

in=$(echo MDLIKYFTFSMIIFILGIWGILLNRRNILIMLMSIELMLLAVNL NFLVFSVSLDDMMGQVFALLVLTVAAAESAIGLAIFVITFRVRGTIAVEFINSIQG)
out=$(echo MDLIKYFTFSMIIFILGIWGILLNRRNILIMLMSIELMLLAVNLNFLVFSVSLDDMMGQVFALLVLTVAAAESAIGLAIFVITFRVRGTIAVEFINSIQG)

sed "s/$in/$out/" Araport11_pep_20220914 > Araport11_pep_20220914_corrected
```
* I used stream editor to take the input sequence and substitute it with the specified output sequence and saved that into a new file named `Araport11_pep_20220914_corrected`.

8. Re-run Diamond using blastp to compare the "Araport11_pep_20220914" peptide sequences to the Zebrafish database
```
cd diamond
diamond blastp --db zebrafish_prot_db.dmnd --query ../Araport11_pep_20220914_corrected --threads 10 --out diamond_zebra_vs_arabidopsis.txt
```
* Diamond only took a few seconds to run
* Reported 177328 pairwise alignments
* Here is an example of the output:

<img width="777" alt="image" src="https://github.com/ShadeNiece/Niece_EPP531_AppliedGenomeAnalytics/assets/115371111/21fd1f4a-b16f-4d32-896a-cfa9984b12bc">





