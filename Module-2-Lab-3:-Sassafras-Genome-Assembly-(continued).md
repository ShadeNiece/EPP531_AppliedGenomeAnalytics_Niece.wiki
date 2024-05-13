# Genome Assessment
## BUSCO Analysis
```
mkdir busco
cd busco
```

Symbolically link the fasta file to the current directory
```
ln -s /pickett_sphinx/projects/EPP531_AGA/niece/sassafras/04_hifiasm/sassafrass_v1.0_s55_4n.hic.p_ctg.fasta .
```

Check if BUSCO is loaded by singualirity
```
singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco --help
```

Run BUSCO
```
singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco -i sassafrass_v1.0_s55_4n.hic.p_ctg.fasta -m genome -l embryophyta -c 5 -o busco_results
```

***** Results: *****

        C:98.8%[S:87.3%,D:11.5%],F:0.6%,M:0.6%,n:1614
        1595    Complete BUSCOs (C)
        1409    Complete and single-copy BUSCOs (S)
        186     Complete and duplicated BUSCOs (D)
        10	Fragmented BUSCOs (F)
        9	Missing BUSCOs (M)
        1614    Total BUSCO groups searched


## Remove Mitochondria and Chloroplast Genome
```
mkdir MT_CP_removal
cd MT_CP_removal

spack load minimap2
```

Make directory to hold organelle genomes
```
/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/organelle_genomes/c.camphora_mitochondria.fasta
/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/organelle_genomes/s.albidum_chloroplast.fasta
```

Map your assembly to the chloroplast genome
```
minimap2 -t 5 -x asm5 s.albidum_chloroplast.fasta sassafrass_v1.0_s55_4n.hic.p_ctg.fasta > sassafras_s.albidum_chloroplast_alignment.paf
```

Copy the following python scripts to the current directory
```
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Busco/find_scaffolds_by_paf_coverage.py .
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Busco/remove_contigs_by_name.py .
```

Find the list of mapping scaffolds
```
python3 find_scaffolds_by_paf_coverage.py sassafras_s.albidum_chloroplast_alignment.paf > sassafras_s.albidum_chloroplast_alignment_list.txt
```

Remove the mapping contigs
```
python remove_contigs_by_name.py sassafras_s.albidum_chloroplast_alignment_list.txt sassafrass_v1.0_s55_4n.hic.p_ctg.fasta
mv sassafrass_v1.0_s55_4n.hic.p_ctg.fasta sassafrass_v1.0_s55_4n.hic.p_ctg-CP_filtered.fasta
```

Use filtered fasta to remove mitochondrial sequences and rerun BUSCO:

Map your assembly to the chloroplast genome
```
minimap2 -t 5 -x asm5 c.camphora_mitochondria.fasta sassafrass_v1.0_s55_4n.hic.p_ctg.fasta > sassafras_c.camphora_mitochondria_alignment.paf
```

Find the list of mapping scaffolds
```
python3 find_scaffolds_by_paf_coverage.py sassafras_c.camphora_mitochondria_alignment.paf > sassafras_c.camphora_mitochondria_alignment_list.txt
```

Remove the mapping contigs
```
python remove_contigs_by_name.py sassafras_c.camphora_mitochondria_alignment_list.txt sassafrass_v1.0_s55_4n.hic.p_ctg.fasta
mv sassafrass_v1.0_s55_4n.hic.p_ctg.fasta sassafrass_v1.0_s55_4n.hic.p_ctg-CP_MT_filtered.fasta
```

Rerun BUSCO on cleaned fasta
```
singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco -i sassafrass_v1.0_s55_4n.hic.p_ctg-CP_MT_filtered.fasta -m genome -l embryophyta -c 5 -o busco_results
```