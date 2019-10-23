# Pre-class reading
None  
# Class Notes
-  Binning genes into larger categories  
    - COGs  
    - EC Numbers  
    - GO  
- Annotating Eukaryotic genomes
    - Using additional information to inform gene calling  

# Class activity
## COGs and EC numbers from prokka output
1. Count the number of genes assigned to a COG
1. Count the number of genes with E.C. numbers

- For fun - Can you extract the lines that have COG or EC numbers assigned to them  
- Even more fun - Which COG/E.C. is found most often in this genome  
- Hint: Try using unix filters such as grep and cut.  

## Eukaryotic annotation

### Obtain the portion of the chromosome 2 of *Drosophila pseudoobscura* from the class GitHub site
-  Navigate to the home page on the course GitHub page
-  Find the file named `D.ps.short.fasta` in the data/in_class directory
-  Find the the link the raw data
-  Set up a wget command to download this file into your annotation directory

### Use augustus to call genes for this region of the chromosome
```{BASH}
augustus --UTR=on --species=fly D.ps.short.fasta > D.ps.gff
```
