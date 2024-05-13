## RepeatModeler and RepeatMasker

### Dependencies Needed

1. Prerequisites: Perl 5.8.0 or higher, Python 3.
2. Databases: [Dfam](https://dfam.org/home), [Repbase](https://www.girinst.org/repbase/)
3. Softwares: [Tandem Repeat Finder (TRF)](https://github.com/Benson-Genomics-Lab/TRF), [RECON](http://eddylab.org/software/recon/), 3. [RMBlast](https://www.repeatmasker.org/rmblast/), [GenomeTools](https://genometools.org/), [LTR_retriever](https://github.com/oushujun/LTR_retriever), [MAFFT](https://mafft.cbrc.jp/alignment/software/), [CD-HIT](https://sites.google.com/view/cd-hit), [NINJA](https://github.com/TravisWheelerLab/NINJA)
4. Search Engine: We will use BLAST.
5. Core Softwares: [RepeatMasker](https://www.repeatmasker.org/RepeatMasker/), [RepeatModeler](https://www.repeatmasker.org/RepeatModeler/)

### Input Data: Redbud Genome

```
pwd
# /pickett_sphinx/projects/EPP531_AGA/niece
```

Input Data: Redbud Genome
```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Genome_Hap2.fasta .
```

### 1. Building Database
```
# Load the right Perl
spack load /ajwoixl

/pickett_shared/software/RepeatModeler-2.0.3/BuildDatabase -name Redbud -engine ncbi Redbud_Genome_Hap2.fasta
```

### 2. RepeatModeler

Working directory: `/pickett_sphinx/projects/EPP531_AGA/niece/redbud_annotation`

Input redbud genome: `ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Genome_Hap2.fasta .`

```
/pickett_shared/software/RepeatModeler-2.0.3/RepeatModeler -pa 3 -engine ncbi -database Redbud 2>&1 | tee 00_Redbud_repeatmodeler.log
```

3. Merge All the repeat libraries
```
cat /pickett_shared/software/RepeatMasker/Libraries/eudicotyledons-rm.fa /pickett_shared/software/RepeatMasker/Libraries/RMRB.fasta /pickett_sphinx/projects/EPP531_AGA/niece/redbud_annotation/Redbud-families.fa > Redbud_totalRepeatLib.fa
```

### 4. RepeatMasker

Working directory: `/pickett_sphinx/projects/EPP531_AGA/niece/redbud_repeatmasker`


Run RepeatMasker
```
#Mask our genome

/pickett_shared/software/RepeatMasker/RepeatMasker \
-lib Redbud_totalRepeatLib.fa \
-e rmblast \
-pa 3 \
-nolow \
-xsmall \
-gff \
Redbud_Genome_Hap2.fasta \
>& Redbud_1.0.0_RMasker.out
```

### 5. Download RNAseq Data from NCBI

Make a SRR-accession list .txt file
```
SRR10584713
SRR21411472
SRR21411471
```

Now lets download the data from NCBI
```
spack load sratoolkit

for i in $(cat srr_accessions.txt);
do
    prefetch $i && fasterq-dump $i
done
```

Merge all the fastq files in their respective pairs and compress them.

### 6. STAR index the masked genome

Copy/softlink your masked genome to current directory
```
spack load star

STAR \
        --runMode genomeGenerate \
        --genomeDir Hap1 \
        --genomeSAindexNbases 13 \
        --genomeFastaFiles Redbud_Ragtag_Salsa_Hap2.masked.fasta \
        --runThreadN 3
```

### 7. STAR Mapping RNAseq Data
```
STAR \
        --genomeDir Hap1 \
        --readFilesIn Redbud_rnaseq_1.fastq.gz Redbud_rnaseq_2.fastq.gz \
        --readFilesCommand zcat \
        --outFileNamePrefix Redbud_Hap1-rna_ \
        --outSAMtype BAM SortedByCoordinate \
        --outSAMstrandField intronMotif \
        --limitBAMsortRAM 107374182400 \
        --runThreadN 10 \
>& star_hap1.out
```

### 8. BRAKER

Working directory: `/pickett_sphinx/projects/EPP531_AGA/niece/redbud_braker`

Input files for BRAKER3
```
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Ragtag_Salsa_Hap2.masked.fasta .
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Hap1-rna_Aligned.sortedByCoord.out.bam .
```

* Download the [orthoDB](https://academic.oup.com/nar/article/51/D1/D445/6814468) protein database for plants.
```
wget https://bioinf.uni-greifswald.de/bioinf/partitioned_odb11/Viridiplantae.fa.gz

#gunzip
gunzip Viridiplantae.fa.gz
```

Set the path for BRAKER and AUGUSTUS config files
```
export BRAKER_SIF=/sphinx_local/images/braker3_latest.sif
export AUGUSTUS_CONFIG_PATH=~/miniconda3/envs/busco/config
echo $AUGUSTUS_CONFIG_PATH
```

Set path for AUGUSTUS config file in singularity interactive shell
```
singularity shell -B $PWD $BRAKER_SIF
export AUGUSTUS_CONFIG_PATH=~/miniconda3/envs/busco/config
echo $AUGUSTUS_CONFIG_PATH

#Exit the interactive shell
Ctrl + D
```

Make a new directory
```
mkdir braker_hap2
```

Script for running BBRAKER
```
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

Check the stats on gff3 file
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

## 9. EnTAP

The Eukaryotic Non-Model Transcriptome Annotation Pipeline ([EnTAP](https://onlinelibrary.wiley.com/doi/full/10.1111/1755-0998.13106)) is designed to improve the accuracy, speed, and flexibility of functional gene annotation for de novo assembled transcriptomes in non-model eukaryotes. [EnTAP Documentation](https://entap.readthedocs.io/en/v0.8.1-beta/introduction.html)

### Background
We are going to be running EnTAP, which will perform functional annotation of the protein fasta we made using BRAKER3. The EnTAP documentation can be found [here](https://github.com/harta55/EnTAP) for more information. 

### Working directory
```
/pickett_sphinx/projects/EPP531_AGA/niece/redbud_entap
```

### Copy 'braker.aa' file to new folder and rename:
```
mkdir redbud_entap
cd redbud_entap
cp /pickett_sphinx/projects/EPP531_AGA/niece/redbud_braker/braker_hap2/braker.aa .
```

### Rename `braker.aa` to `Ccanadensis_protein_hap1.fasta`
```
mv braker.aa Ccanadensis_protein_hap1.fasta
```


### Load required dependencies
```
spack load diamond@2.0.4%gcc@8.4.1
spack load rsem
spack load interproscan
spack load transdecoder
````

### Run EnTAP
```
screen -S run_entap
```

```
/sphinx_local/software/EnTAP-1.0.0/bin/EnTAP \
--runP \
-i Ccanadensis_protein_hap1.fasta \
--ini /sphinx_local/software/EnTAP-1.0.0/entap_config_Oct2023.ini \
-d /sphinx_local/software/EnTAP-1.0.0/bin/uniprot_sprot.dmnd \
-t 5
```

Results will be contained in the `entap_outfiles` directory.
```
/pickett_sphinx/projects/EPP531_AGA/niece/redbud_entap/entap_outfiles
```

### Calculate the number of genes that were annotated using EnTAP:
```
grep '>' annotated_without_contam.faa | wc -l
```
Results: 24626

Genes annotated using BRAKER3: 21716

### Percentage of genes retained from structural annotation to functional annotation:
(21716 / 24626)*100=88.18%