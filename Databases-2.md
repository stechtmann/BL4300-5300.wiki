# Pre-class reading
[e-utilities for the command line](https://pdfs.semanticscholar.org/f1f4/bb20a2abcf152521aaae1634b4fa8adf044a.pdf?_ga=2.33597409.1503667333.1568378552-454060695.1568378552) Pages 1 - 6

# Class notes
- Accessing databases from the command line ([E-utilities](https://www.ncbi.nlm.nih.gov/books/NBK25497/))    
- Anatomy of key data files from NCBI

# In class assignment
**Part 1**  Install e-utilities  
-  log in to colossus
-  download and install e-utilities in your home directory
```{BASH}
cd ~
/bin/bash
perl -MNet::FTP -e '$ftp = new Net::FTP("ftp.ncbi.nlm.nih.gov", Passive => 1); $ftp->login; $ftp->binary; $ftp->get("/entrez/entrezdirect/edirect.tar.gz");'
gunzip -c edirect.tar.gz | tar xf -
rm edirect.tar.gz
builtin exit
export PATH=${PATH}:$HOME/edirect >& /dev/null || setenv PATH "${PATH}:$HOME/edirect"
./edirect/setup.sh
```
This downloads several scripts into an "edirect" folder in the user's home directory. The setup.sh script then downloads any missing Perl modules, and may print an additional command for updating the PATH environment variable in the user's configuration file. Copy that command, if present, and paste it into the terminal window to complete the installation process. The editing instructions will look something like:
```{BASH}
  echo "export PATH=\$PATH:\$HOME/edirect" >> $HOME/.bash_profile
```

**Part 2**
-  Use E-utilities to determine how many papers Dr. Techtmann has published.
  - **Important command esearch - this will search for a query and return important summary stats**
```BASH
esearch -db=pubmed -query="Techtmann"
```

**Part 3** 
-  Download fasta sequence for the mRNA for the human beta globin gene.  
-  Using the accession number for the mRNA for human beta globin gene (NM_000518.5)  
```{BASH}
efetch -db=sequences -id=NM_000518.5 -format=fasta>HBB.fasta
```

**Part 4** 
-  Download the fasta sequence for the protein sequence for the human beta globin gene encoded by accession number  (NM_000518.5)  

```{BASH}
efetch -db=sequences -id=NM_000518.5 -format=fasta_cds_aa>HBB_aa.fasta
``` 
**Part 5** 
- Download the genbank file for the whole genome of *H. influenzae*.  
- Download the genbank file *H influenzae* (Accession Number: LNKQ01000001) genome from NCBI using E-utilites package
  - **Important command efetch - this will find and download data**  
```BASH
efetch -db=sequences -id=LNKQ01000001 -format=gb>H_influ.gbk
```

**Part 6**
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