# Sassafras QC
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

## 3. Symbolically link HiFi and Hi-C data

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

## 4. 
```
md5sum .pbi
cat .md5

## 5. HiFi longQC
1. Navigate to new directory
```
cd ../
mkdir 02_longqc
cd 02_longqc
```
2. Edit and save bash script to run longqc through singularity
Open bash script
`nano ~/.bashrc`
Add at the end of bash script
`export PATH=$PATH:/pickett_shared/software/apptainer_unprivileged/bin/`
Save change
`source ~/.bashrc`
Test longqc
`apptainer exec -B $PWD /sphinx_local/images/longqc_latest.sif* longQC.py --version`
Create screen to run longqc
`screen -S run_longqc`
Run longqc
`apptainer exec -B $PWD /sphinx_local/images/longqc_latest.sif* longQC.py sampleqc -x pb-hifi -p 4 -o longqc_out/ ../01_data/m84109_240206_204137_s2.hifi_reads.bc2017.bam`

