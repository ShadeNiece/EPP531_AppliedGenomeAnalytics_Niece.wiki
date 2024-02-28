## 1. Downsample the HiFi reads to 30X
```
# spack load seqtk
# seqtk sample -s100 <input.fq> <no. sequences> > <new_name.fq>
```

```
spack load seqtk
seqtk sample -s100 sassafras_samtools_HiFi_reads.fq 1587470 > sassafras_30x_hifi.fq
```
* `-s100`: randomize 
* `1587470`: no. sequences = (total bases/current coverage)* desired coverage = (5450316/103)*30x coverage = 1587470