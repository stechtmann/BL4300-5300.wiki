# Pre class reading
[A General bioinformatics background of sequence assembly](https://doi.org/10.1371/journal.pone.0169662.s001) from [Comparing and Evaluating Metagenome Assembly Tools from a Microbiologist’s Perspective - Not Only Size Matters!](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0169662).

**You only have to the read the general bioinformatics background**


# Pre-class program install
### Install SPAdes
```{BASH}
conda create -n de_novo -c bioconda -c conda-forge fastqc=0.11.5 \
             trimmomatic=0.36 spades=3.11.1 quast=5.0.2 \
             bowtie2=2.2.5 java-jdk=8.0.112 --yes
```

# Class notes  
- The challenge of *De novo* assembly  
- Overlap Layout Consensus  
- De bruijn graphs  

# In-class Assignment
### Make a directory for de novo assembly of T1 in the in_class_assignments directory
```{BASH}
mkdir de_novo_assembly
```
### Copy T1_filtered reads into this directory
```{BASH}
cp trimming/T1_R1_cutadapt.fastq de_novo_assembly/
cp trimming/T1_R2_cutadapt.fastq de_novo_assembly/
```
