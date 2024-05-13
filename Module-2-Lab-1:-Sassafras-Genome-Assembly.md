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

## 5. QC of HiFi Data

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
<img width="797" alt="image" src="https://github.com/ShadeNiece/EPP531_AppliedGenomeAnalytics_Niece/assets/115371111/5f5d57c5-4558-4610-a483-71ca9a6dc347">

* mean read length: 15,158.968
* N50: 15,832.000
* mean per read coverage: 69.573


## 6. Convert BAM to fastq
Spack load samtools
```
cd ../01_data
spack list samtools
spack load samtools
spack load samtools@1.15.1
```


```
bedtools bamtofastq -i m84109_240206_204137_s2.hifi_reads.bc2017.bam -fq sassafras_bedtools_HiFI_reads.fq
```

or 

```
samtools bam2fq m84109_240206_204137_s2.hifi_reads.bc2017.bam > sassafras_samtools_HiFI_reads.fq
```
You can exit screen here

# Sassafras Hi-C FastQC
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

4. Run fastqc on Hi-C files
```
fastqc ../01_data/*fastq.gz -o Hi-C_fastqc
```

[FastQC R1 Results](https://drive.google.com/file/d/1iFZfAbw-lL48PO4ybKM3WpSzZvDGo380/view)

[FastQC R2 Results](https://drive.google.com/file/d/14lz7mx5I_cdIxI9FZw1BmsPOKhP0_6vV/view)


# Sassafras hifiasm (04_hifiasm)
## 1. Downsample the HiFi reads

To prepare the reads on ISAAC, I changed into my raw data directory and ran the following:
```
cd /lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/raw_data/PacBioHiFi
```

```
nano run_bam2fastq.qsh
```

```
bedtools bamtofastq -i m84109_240206_204137_s2.hifi_reads.bc2017.bam -fq sassafras_bedtools_HiFi_reads.fq
```

```
bash run_bam2fastq.qsh
```

Next, link the reads into the seqtkk folder.
```
ln -s ../../raw_data/PacBioHiFi/sassafras_HiFi_reads.fq .
```

Run seqtk to downsample my reads to 30X as per the in-class exercise.
```
nano run_seqtk_downsample.qsh

#!/bin/bash
#SBATCH --job-name=seqtk
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=150G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=12:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate seqtk

seqtk sample \
        -s100 \
        sassafras_HiFi_reads.fq \
        1587470.68 \
        > sassafras_HiFi_reads_ds-30X.fq
```

* `-s100`: randomize 
* `1587470`: no. sequences = (total bases/current coverage)* desired coverage = (5450316/103)*30x coverage = 1587470

```
sbatch run_seqtk_downsample.qsh
```

## 2. Hifiasm: diploid
directory: `/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/03_hifiasm_diploid`

1. Link raw data:
```
../../raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R*.fastq.gz
../../raw_data/PacBioHiFi/sassafras_HiFI_reads.fq
```

2. Run hifiasm on the following parameters to test two diploid assemblies.

Test 1: `-u 1` and `-s 0.40`

Test 2: `-u 1` and `-s 0.45`

```
nano run_hifiasm.qsh

#!/bin/bash
#SBATCH --job-name=hifiasm
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=400G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=72:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=zsmith10@vols.utk.edu
#SBATCH -o %x_%A_%a.out
#SBATCH -e %x_%A_%a.err

eval "$(conda shell.bash hook)"
conda activate hifiasm

hifi_reads=sassafras_HiFi_reads.fq
hic_r1=salbidum01_1334141_S3HiC_R1.fastq.gz
hic_r2=salbidum01_1334141_S3HiC_R2.fastq.gz
outfile=sassafrass_v1.0

echo "HiFi Reads: $hifi_reads"
echo "ONT Reads: $ont_reads"
echo "HiC Read 1: $hic_r1"
echo "HiC Read 2: $hic_r2"

hifiasm \
        -o ${outfile}_s40_1700m_u \
        -t 30 \
        --hg-size 1700m \
        -s 0.40 \
        -u 1 \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_sassafrass_s40_1700m_u.log

hifiasm \
        -o ${outfile}_s45_1700m_u \
        -t 30 \
        --hg-size 1700m \
        -s 0.45 \
        -u 1 \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_sassafrass_s45_1700m_u.log
```

```
sbatch run_hifiasm.qsh`
```

We then converted the GFA files to FASTA format with gfatools.
```
nano run_gfa2fasta.qsh

for file in *.gfa
do
    outfile=$(basename $file | sed 's/.gfa/.fasta')
    gfatools \
        gfa2fa \
        $file \
        $outfile
done
```

```
sbatch run_gfa2fasta.qsh
```

5. Finally, we used BBmap to generate some basic stats.
```
nano run_bbmap.qsh

#!/bin/bash
#SBATCH --job-name=run_bbmap_stats
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"

conda activate bbmap

# get stats

# hap1
/nfs/home/lwy647/.conda/envs/bbmap/bin/stats.sh -Xmx20g \
in=sassafrass_v1.0_s55.hic.hap1.p_ctg.fasta \
> sassafrass_v1.0_s55.hic.hap1.p_ctg.stats.txt

# hap2
/nfs/home/lwy647/.conda/envs/bbmap/bin/stats.sh -Xmx20g \
in=sassafrass_v1.0_s55.hic.hap2.p_ctg.fasta \
> sassafrass_v1.0_s55.hic.hap2.p_ctg.stats.txt

# primary
/nfs/home/lwy647/.conda/envs/bbmap/bin/stats.sh -Xmx20g \
in=sassafrass_v1.0_s55.hic.p_ctg.fasta \
> sassafrass_v1.0_s55.hic.p_ctg.stats.txt
```

```
sbatch run_bbmap.qsh
```

## 3. Hifiasm: tetraploid

Directory: `/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/03_hifiasm_polyploid`

1. Link raw data.
```
../../raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R*.fastq.gz
../../raw_data/PacBioHiFi/sassafras_HiFI_reads.fq
```

2. Retry assemblies using tetraploid parameters. Here, I ran an initial test with default settings, then followed up with adjusted parameters based on the initial tetraploid assembly test. For the test run...

```
nano run_hifiasm.qsh

#!/bin/bash
#SBATCH --job-name=hifiasm
#SBATCH --nodes=1
#SBATCH --ntasks=40
#SBATCH --mem=400G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=168:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=zsmith10@vols.utk.edu
#SBATCH -o %x_%A_%a.out
#SBATCH -e %x_%A_%a.err

eval "$(conda shell.bash hook)"
conda activate hifiasm

hifi_reads=sassafras_HiFi_reads.fq
hic_r1=salbidum01_1334141_S3HiC_R1.fastq.gz
hic_r2=salbidum01_1334141_S3HiC_R2.fastq.gz
outfile=sassafrass_v1.1_4n

echo "HiFi Reads: $hifi_reads"
echo "HiC Read 1: $hic_r1"
echo "HiC Read 2: $hic_r2"

hifiasm \
        -o ${outfile}_s55_4n \
        -t 30 \
        --hg-size 900m \
       --n-hap 4 \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_sassafrass_s55_4n.log
```

```
sbatch run_hifiasm.qsh
```

3. I then used the unitig assembly to refine the genome size and adjusted down the -s parameter due to uneven haplotype size estimates (from 800-900 Mb). The estimated haploid genome size based on the unitig assembly is: ~3.547 Gb / 4 haplotypes = ~887Mb

```
nano run_hifiasm.qsh

#!/bin/bash
#SBATCH --job-name=hifiasm
#SBATCH --nodes=1
#SBATCH --ntasks=40
#SBATCH --mem=400G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=168:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=zsmith10@vols.utk.edu
#SBATCH -o %x_%A_%a.out
#SBATCH -e %x_%A_%a.err

eval "$(conda shell.bash hook)"
conda activate hifiasm

hifi_reads=sassafras_HiFi_reads.fq
hic_r1=salbidum01_1334141_S3HiC_R1.fastq.gz
hic_r2=salbidum01_1334141_S3HiC_R2.fastq.gz
outfile=sassafrass_v1.1_4n

echo "HiFi Reads: $hifi_reads"
echo "HiC Read 1: $hic_r1"
echo "HiC Read 2: $hic_r2"

hifiasm \
        -o ${outfile}_s40_4n \
        -t 40 \
        -s 0.40 \
        --hg-size 887m \
        --n-hap 4 \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_sassafrass_s40_4n.log

hifiasm \
        -o ${outfile}_s45_4n \
        -t 40 \
        -s 0.45 \
        --hg-size 887m \
        --n-hap 4 \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_sassafrass_s45_4n.log

hifiasm \
        -o ${outfile}_s50_4n \
        -t 40 \
        -s 0.50 \
        --hg-size 887m \
        --n-hap 4 \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_sassafrass_s50_4n.log
```

```
sbatch run_hifiasm.qsh
```

4. We then converted the GFA files to FASTA format with gfatools. The normal awk way that we convert these GFAs to FASTA does not work properly.
```
nano run_gfa2fasta.qsh


for file in *.gfa
do
    outfile=$(basename $file | sed 's/.gfa/.fasta')
    gfatools \
        gfa2fa \
        $file \
        $outfile
done
```

```
sbatch run_gfa2fasta.qsh
```

5. Finally, we used BBmap to generate some basic stats.
```
nano run_bbmap.qsh

#!/bin/bash
#SBATCH --job-name=run_bbmap_stats
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate bbmap

# get stats

for file in *hic*.fasta
do
    outfile=$(basename $file | sed 's/.fasta/.stats.txt/')

    /nfs/home/lwy647/.conda/envs/bbmap/bin/stats.sh -Xmx20g \
    in=$file \
    > $outfile
done
```

```
sbatch run_bbmap.qsh
```

