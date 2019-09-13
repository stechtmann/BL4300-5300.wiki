# Pre class reading
[Genbank file overview](https://www.ncbi.nlm.nih.gov/Sitemap/samplerecord.html)  
**Optional, but an important reference**  
[Sequence file types](https://www.ncbi.nlm.nih.gov/sra/docs/submitformats/#illumina)  

# Class notes  
- Anatomy of key data types from NCBI  
- Running custom scripts.
- For loops and if statements (If there is time)  

# In class assignments
Start by moving into the `in_class_assignment` directory and creating a directory for handing_sequence_data

## Part 1 - Download a genbank file for the genome for the chromosome 4 of *Arabidopsis thaliana* (CP002687.1) using efetch.  

1. To start off we are going to use the commands we learned last class to download the genbank file for chromosome 4 of *Arabidopsis thaliana* (CP002687.1)  
1. To do this we will use efetch.  
```BASH
efetch -db=nucleotide -id=CP002687.1 –format=gb>A.thaliana_ch4.gbk
```
## Part 2 - Use the custom script `genbank_to_fasta.py` to convert the `genbank` file to a `fasta`.  
1. Next we will download a custom script to convert the genbank file into a fasta file of protein sequences.  To do this we will use the wget command which can be used to download files from a url.
```BASH
wget https://rocaplab.ocean.washington.edu/files/genbank_to_fasta_v1.2.zip
```
1. This is a zipped file, so we must first unzip the file.  
```BASH
unzip genbank_to_fasta_v1.2.zip
```
1. This creates a directory with two files in the director
   1. The python script.
   1. A readme with information about the script.

1. Change directory into the `genbank_to_fasta_v1.2` directory.
```BASH
cd genbank_to_fasta_v1.2
```

1. Move the `genbank_to_fasta.py` script to the handeling_sequence_data directory.
```BASH
mv genbank_to_fasta.py ..
```

1. Now we will run the script to convert the `A.thaliana_ch4.gbk` file to a fasta called `A.thaliana_ch4.fasta`
```BASH
python genbank_to_fasta.py -i A.thaliana_ch4.gbk -o A.thaliana_ch4.fasta
```