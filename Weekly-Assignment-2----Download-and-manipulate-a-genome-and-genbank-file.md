# Part 1 - Converting genbank files to `.fasta` files
- Use e-utilities to download the genbank file for the chloroplast from the coffee genome (Accession number = NC_008535.1)  
- Use the python script `genbank_to_fasta.py` which was used in class to create a `.fasta` file of the protein sequences. 

# Part 2 - BASH script to download and convert a file
- Write a BASH script to do the following
-  Download the genbank file for the  the genome of *E. coli* K12 (Accession number = CP000948.1)
-  Extract the protein sequences from this file.

# Part 3 - For loops
- Use `wget` to download the `.tar` archive `lots-o-genomes.tar.gz` from the github site. 
```BASH
wget https://raw.githubusercontent.com/stechtmann/BL4300-5300/master/data/Weekly_Assignment_data/lots_o_genomes.tar.gz
``` 
- untar and unzip the archive.  
```BASH
tar xzvf lots_o_genomes.tar.gz
```
- Write a bash script to extract the amino acid sequences for all of the genbank files in the archive.  