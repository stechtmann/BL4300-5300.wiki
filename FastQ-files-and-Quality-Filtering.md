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
Perform the Trimming
```{BASH}
trimmomatic PE -phred33 Metagenome1_R1.fastq.gz Metagenome1_R2.fastq.gz M1_paired_R1.fq.gz M1_unpaired_R1.fq.gz M1_paired_R2.fq.gz M1_unpaired_R2.fq.gz ILLUMINACLIP:/home/campus14/smtechtm/miniconda3/pkgs/trimmomatic-0.39-hdfd78af_2/share/trimmomatic/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
```
Let's break this command down a little bit:  
`timmomatic` - program name  
`PE` - Specifies that type of data paired end.  
`-phred33` - Specifies the coding for the quality scores in our `.fastq` file.  
This is followed the input data `R1` and `R2`  
This is then followed the ouput files  
`ILLUMINACLIP` - this removes the sequencing adapters that might have been read through  
`LEADING` - Removes a set number of bp from front of every sequence.  
`TRAILING` - Removes a set number of bp from end of every sequence.  
`MINLEN` - Removes sequences that are shorter than this length after trimming.  