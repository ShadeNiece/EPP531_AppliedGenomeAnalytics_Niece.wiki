copy 'braker.aa' file to new folder and rename:
```
mkdir redbud_entap
cd redbud_entap
cp .
```

Rename
mv braker.aa Ccanadensis_protein_hap1.fasta


Load required dependencies
```
spack load diamond@2.0.4%gcc@8.4.1
spack load rsem
spack load interproscan
spack load transdecoder
````