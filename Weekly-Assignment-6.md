You recently isolate a thermophilic bacterium from the deep subsurface. You are interested in identifying all of the heat shock related proteins in this organism.  You perform gene calling to predict the protein sequences in this unknown organism.  Use BLAST to identify the protein coding 

## Perform the following steps
-  Download the list of proteins from the unknown thermophile.
```{BASH}
wget https://github.com/stechtmann/BL4300-5300/raw/master/data/Weekly_Assignment_data/Unk_therm.faa
```
-  Make a blastable database for those protein sequences  
-   Query the blastable database with `hsp.fasta`
```{BASH}
wget https://github.com/stechtmann/BL4300-5300/raw/master/data/Weekly_Assignment_data/HSP_prot.fasta
```

## Answer the following questions.
1.  How many HSPs were found in the unknown organism?
1.  Provide your justification for how many HSPs were in the organism (use information in the BLAST ouput E-value, length, percent ID, etc).
1.  How many HSP have paralogs?
1.  Provide a justification for the presence of paralogs.  
1.  Upload your answers including a link to the github page to canvas.