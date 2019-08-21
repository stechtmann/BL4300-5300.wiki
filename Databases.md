# Pre Class Reading  
[The FAIR Guiding Principles for scientific data management and stewardship](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4792175/)  
[NCBI Genbank Overview](https://www.ncbi.nlm.nih.gov/genbank/)  
[Accession number information](http://www.nslc.wustl.edu/elgin/genomics/bio4342/1archives/2006/AccReference.pdf)  

# Class notes  
- FAIR data
- Overview of databases and accession numbers  
- Types of sequencing data available from NCBI
- Accessing databases from the command line ([E-utilities](https://www.ncbi.nlm.nih.gov/books/NBK25497/))    
- Anatomy of key data files from NCBI

# In class assignment
*Part 1*  
- Download the genbank file *H influenzae* (Accession Number: LNKQ01000001) genome from NCBI using E-utilites package
  - **Important command efetch - this will find and download data**  
```BASH
efetch -db=sequences -id=LNKQ01000001 -format=gb>H_influ.gbk
```

*Part 2*
-  Use E-utilities to determine how many papers Dr. Techtmann has published.
  - **Important command esearch - this will search for a query and return important summary stats**
```BASH
esearch -db=pubmed -query"Techtmann"
```

*Part 3*
- Use a series of piped commands to extract the taxonomy (Lineage) for the following list of protein accession numbers.  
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
esearch -db=protein -query=WP_144390887.1,YP_001087193.1,WP_002599547.1,WP_130005424.1,WP_052886798.1,WP_088857273.1,WP_048196754.1  | elink -target taxonomy |efetch -format xml|xtract -pattern TaxaSet -sep "\n" -element Lineage>hemoglobin_taxonomy.txt
```