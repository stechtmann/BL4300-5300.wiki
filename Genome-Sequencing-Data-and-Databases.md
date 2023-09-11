# Pre-class reading
Watch this [video](https://www.youtube.com/watch?v=s9UbA7VyISQ) on the evolution of DNA sequencing and take notes.  This video provides a great overview of the history of sequencing technologies, both extant and extinct.  This is a really important foundation for doing further analysis of genome data as well as interpreting papers. 

[e-utilities for the command line](https://pdfs.semanticscholar.org/f1f4/bb20a2abcf152521aaae1634b4fa8adf044a.pdf?_ga=2.33597409.1503667333.1568378552-454060695.1568378552) Pages 1 - 6

# Class notes
- Accessing databases from the command line ([E-utilities](https://www.ncbi.nlm.nih.gov/books/NBK25497/))    
- Anatomy of key data files from NCBI

# In class assignment
## Set up
-  log in to colossus

### Activate the conda environment.
```{BASH}
mamba activate Applied_Genomics
```
### Change into the directory for today's work
```{BASH}
cd scratch/InClass/Sequences/
```

## Use E-utilities to determine how many papers Dr. Techtmann has published.
  - **Important command esearch - this will search for a query and return important summary stats**
```{BASH}
esearch -db pubmed -query "Techtmann"
```

## Download fasta sequence for the E. coli genome (GCF_000005845.2).  
```{BASH}
efetch -db sequences -id NC_007503.1 -format fasta > C.hydrogenoformans_Z-2901.fasta
```

## Download the fasta sequence for the protein sequence for the human beta globin gene encoded by accession number  (NM_000518.5)  

```{BASH}
efetch -db sequences -id NC_007503.1 -format=fasta_cds_aa > C.hydrogenoformans_Z-2901_aa.fasta
``` 

## Download the genbank file for the whole genome of *H. influenzae*.  
- Download the genbank file *H influenzae* (Accession Number: LNKQ01000001) genome from NCBI using E-utilites package
  - **Important command efetch - this will find and download data**  
```BASH
efetch -db=sequences -id=LNKQ01000001 -format=gb>H_influ.gbk
```

## Pipe commands practice
- Use a series of piped commands to extract the taxonomy (Lineage) for the following list of anaerobic carbon monoxide protein accession numbers.  
    - WP_144390887.1
    - YP_001087193.1
    - WP_002599547.1
    - WP_130005424.1
    - WP_052886798.1
    - WP_088857273.1
    - WP_048196754.1

**Important commands**
  - **esearch - to find the entries**  
  - **elink - to connect protein database to taxonomy database**  
  - **efetch - to collect the taxonomic information (this is more than you need)**  
  - **xtract - to just collect the Lineage information**  

```BASH
esearch -db protein -query WP_144390887.1,YP_001087193.1,WP_002599547.1,WP_130005424.1,WP_052886798.1,WP_088857273.1,WP_048196754.1  | elink -target taxonomy |efetch -format xml|xtract -pattern TaxaSet -sep "\n" -element Lineage>hemoglobin_taxonomy.txt
```
Let's break this command out a bit and discuss the different portions of the pipe.

## find the entries that map to these accession numbers
```{BASH}
esearch -db protein -query WP_144390887.1,YP_001087193.1,WP_002599547.1,WP_130005424.1,WP_052886798.1,WP_088857273.1,WP_048196754.1  
```
- `esearch` - Command to search NCBI
- `-db protein` - Search for these in the protein database
- `query` - a comma separated list of accession numbers

The output from this command is a text file with the entries.

## link those protein sequences to another database

```{BASH}
elink -target taxonomy
```

## Fetch the xml from the taxonomy database

```{BASH}
efetch -format xml
```

## Extract the lineage section from the xml file
```{BASH}
xtract -pattern TaxaSet -sep "\n" -element Lineage
```
