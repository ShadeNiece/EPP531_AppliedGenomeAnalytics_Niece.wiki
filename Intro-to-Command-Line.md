## 1. Login to Sphinx and make directories
```
ssh lwy647@sphinx.ag.utk.edu
cd /pickett_sphinx/projects/EPP531_AGA
mkdir niece
cd niece
mkdir exercise_1
cd exercise_1
```

## 2. Download fasta files to local desktop and secure copy to Sphinx
```
scp *.txt 'lwy647@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/niece/exercise_1'
```

## 3. Go back to Sphinx and make nano script to count number of sequences in fasta files
```
cd /pickett_sphinx/projects/EPP531_AGA/niece/exercise_1
```

```
nano script.sh
cat *.txt | grep ">" | wc -l
```

## 4. Run script using bash
```
bash script.sh
```

* This resulted in the following output that tells us we have 15 sequences
```
(base) [lwy647@sphinx exercise_1]$ bash script.sh
15
```