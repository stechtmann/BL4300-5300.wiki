# Pre class reading
[A field guide to genome sequencing](https://onlinelibrary.wiley.com/doi/epdf/10.1111/eva.12178)  

# Class notes  
- Anatomy of a `.fastq` file  
- Phred Scores  
- Sequencing artifacts  
- Types of quality trimming  
  - Hard cut  
  - Sliding window  

# In-class assignment

## Install important programs
See the [installing packages page](https://github.com/stechtmann/BL4300-5300/wiki/Installing-packages)

## Download the data that you need.
Using the gdown command we'll download the forward and reverse reads from a metagenome from my lab.
```{BASH}
gdown.pl https://drive.google.com/file/d/1oEjh3IzhnacVmvwvJ6vYH_vT2aXlrMZG/edit Metagenome1_R1.fastq.gz
gdown.pl https://drive.google.com/file/d/11o24LT-x2L1miJ2pEVkRBRdcOJffoQFg/edit Metagenome1_R2.fastq.gz
```
Once we have the files downloaded let's assess the quality of the reads.
```{BASH}
fastqc Metagenome1_R1.fastq.gz
```
