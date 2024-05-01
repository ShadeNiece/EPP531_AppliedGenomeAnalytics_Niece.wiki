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