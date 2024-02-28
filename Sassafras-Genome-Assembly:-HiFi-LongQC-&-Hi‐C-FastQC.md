# Sassafras HiFi LongQC (02_longqc)
## 1. Login to Sphinx and go to desired directory and make directory to work in.
```
cd /pickett_sphinx/projects/EPP531_AGA/niece
mkdir sassafras
cd sassafras
```

## 2. Create data directory
```
mkdir 01_data
cd 01_data
```

## 3. Symbolically link HiFi and Hi-C data from Lav's directory

HiFi data:

```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/m84109_240206_204137_s2.hifi_reads.bc2017.bam .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/m84109_240206_204137_s2.hifi_reads.bc2017.bam.pbi .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/gbru.m84109_240206_204137_s2.hifi_reads.bc2017.bam.md5 .
```

Hi-C data

```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R1.fastq.gz .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R2.fastq.gz .
```

## 4. Make sure all data is present
```
md5sum .pbi
cat .md5
```

## 5. HiFi LongQC (version )

Navigate to new directory
```
cd ../
mkdir 02_longqc
cd 02_longqc
```

Edit and save bash script to run longqc through singularity
1. Open bash script
```
nano ~/.bashrc
```

2. Add at the end of bash script
```
export PATH=$PATH:/pickett_shared/software/apptainer_unprivileged/bin/
```

3. Save change
```
source ~/.bashrc
```

4. Test longqc
```
apptainer exec -B $PWD /sphinx_local/images/longqc_latest.sif* longQC.py --version
```

5. Run longqc

Create screen to run longqc
```
screen -S run_longqc
```

```
nano run_lonqc.sh
```

```
apptainer exec -B $PWD,/pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi /sphinx_local/images/longqc_latest.sif* longQC.py sampleqc -x pb-hifi -p 4 -o longqc_out/ /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/m84109_240206_204137_s2.hifi_reads.bc2017.bam
```
Information about longQC interpretation:
* Want mean and variance to be the same
* There should be a sharp GC content curve (ideal GC content ~ 35-35%)
* Multiple GC content peaks indicates presence of more than one peak
* Flanking region peak needs to be around 0 for the 5' and 3' end graphs
* Sequence complexity: varies but generally 0.2-0.4 unless looking at hybrid or highly heterogeneous organism, which would be higher
 
Secure copy the output to your local desktop to view:
```
cd /Users/sniece/Desktop/EPP531_applied_genome_analytics/sassafrass_genome
scp 'lwy647@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/niece/sassafras/03_hic_fastqc/longqc_out/' .
```

LongQC Output examples:



## 6. Convert BAM to fastq (01_data)
Spack load samtools
```
cd ../01_data
spack list samtools
spack load samtools
spack load samtools@1.15.1
```

```
samtools bam2fq m84109_240206_204137_s2.hifi_reads.bc2017.bam > sassafras_samtools_HiFI_reads.fq
```
You can exit screen here

# Sassafras Hi-C FastQC (03_hic_fastq)
## Hi-C fastqc (03_hic_fastqc)
1. Make new directory
```
cd /pickett_sphinx/projects/EPP531_AGA/niece/sassafras
mkdir 03_hic_fastq
cd 03_hic_fastqc
```

2. Spack load fastqc
```
spack load fastqc
```

3. Make fastqc script:
```
nano run_hic_fastqc.sh
```

4. Run fastqc (version )
```
fastqc ../01_data/*fastq.gz -o Hi-C_fastqc
```

# Sassafras hifiasm (04_hifiasm)
## 1. Downsample the HiFi reads to 30X

Spack load seqtk
```
spack load seqtk
```

Run seqtk to downsample
```
seqtk sample -s100 sassafras_samtools_HiFi_reads.fq 1587470 > sassafras_30x_hifi.fq
```
* `-s100`: randomize 
* `1587470`: no. sequences = (total bases/current coverage)* desired coverage = (5450316/103)*30x coverage = 1587470

## 2. Run hifiasm with Hi-C data (version )

```
nano run_hifiasm.sh
```

```
/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_with_Hi-C \
-t 3 \
--hg-size 800m \
--h1 ../01_data/salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 ../01_data/salbidum01_1334141_S3HiC_R2.fastq.gz \
../01_data/sassafras_samtools_HiFI_reads.fq
```
