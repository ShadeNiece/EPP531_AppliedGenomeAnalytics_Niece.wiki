### 1. Create new screen named "lab_1"
```
screen -S lab_1
```

### 2. Create new directory named "Commandline_Lab"
```
mkdir Commandline_Lab
```

### 3. Change into the directory you just made
```
cd Commandline_Lab
```

### 4. Check contents of the directory
```
ls -l
```

### 5. Make text file named "Text_1.txt" and write "Welcome to Applied Genome Analytics" into it
```
nano Text_1.txt
Welcome to Applied Genome Analytics
```

### 6. Save the file
control s then control x to save and exit

### 7.Rename the file to "Myfile_1.txt"
```
mv Text_1.txt Myfile_1.txt
```

### 8. Export the file from Sphinx to your local computer
I first went to my desired directory on my local computer
```
cd /Users/sniece/Desktop/Applied Genome Analytics/Lab_1
```

I then secure copied:
```
scp 'lwy647@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/niece/Commandline_Lab/Myfile_1.txt' .
```

### 9. Delete the file "Myfile_1.txt"
```
rm Myfile_1.txt
```

### 10. Import the file "Myfile_1.txt" from local to Sphinx
I made sure to be on my local computer first
```
scp Myfile_1.txt 'lwy647@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/niece/Commandline_Lab'
```

### 11. Download the data onto your computer
I just manually downloaded the data directory from the google drive onto my local directory, whose path is:
```
/Users/sniece/Desktop/Applied Genome Analytics/Lab_1
```

### 12. Import the folder to the current working directory
```
scp -r data/ 'lwy647@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/niece/Commandline_Lab'
```

### 13. Count the number of files in the folder
```
ls | wc -l
```
This shows 3 files in the `data` directory

### 14. Peek into the file named "mgGenes.txt"
```
less mgGenes.txt
```

### 15. Count the number of genes in the file named "mgGenes.txt"
```
cat mgGenes.txt | grep "MG" | wc -l
```
This shows 525

### 16. List the first 10 and last 10 lines of the file "mgGenes.txt"
```
head -n 10 mgGenes.txt
tail -n 10 mgGenes.txt
```

### 17. Count the number of genes on positive strand of "mgGenes.txt"
```
cat mgGenes.txt | grep "+" | wc -l
```
This shows 299

### 18. Count the number of genes on negative strand of "mgGenes.txt"
```
cat mgGenes.txt | grep "-" | wc -l
```
This shows 227

### 19. Compare it to the number of genes
```
x=$((299+227)); echo $x
```
This gives 526. Original count was 525, so one is being counted twice.

### 20. Find the flaw
```
cut -f 5 mgGenes.txt | grep "-"
```
This showed rpmG-2 and polC-2 that have a "-" in their name

### 21. Edit the file named "mgGenes.txt" in the text editor and repeat step 17 & 18 and count the number of genes again
```
nano mgGenes.txt
I then manually deleted the dashes then control s and control x to save
```

### 22. Extract the "+" genes excluding the gene names into new file "Plus_genes.txt"
```
cut -f 1-4 mgGenes.txt | grep "+" > Plus_genes.txt
```

### 23. Extract the "-" genes excluding the gene names into new file "Minus_genes.txt"
```
cut -f 1-4 mgGenes.txt | grep "-" > Minus_genes.txt
```

### 24. Count the number of genes again in both files
```
cat Plus_genes.txt | grep "+" | wc -l
cat Minus_genes.txt | grep "-" | wc -l
```
299

226

```
x=$((299+226)); echo $x
```
525, so we're good now

### 25. Extract line 250 from the file "mgGenes.txt"
```
head -n 250 mgGenes.txt | tail -n 1
```
MG_228	274653	275135	+	dhfR


### 26. Exit the screen
```
screen -D 456527
```