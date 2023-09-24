# Pre class reading
[bowtie2 paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3322381/)

# Class Notes
- Review of Alignments
- Reference based genome assembly
- Examples with bowtie

# In-Class Assignment

## Change into the scratch InClass directory

```{BASH}
cd scratch/InClass/
```
### Make new directory for today's work

```{BASH}
mkdir reference
cd reference
```
### Make sure the data is in the directory
- We're going to use our the E. coli K12 reference genome.  

#### Download the E. coli K12 reference genome

```{BASH}
wget https://github.com/stechtmann/BL4300-5300/raw/master/data/In_class/E.coli_K12.fasta
```

#### Download the cleaned reads from the DBNPA adapted strain.

```{BASH}
gdown -O E.coli_DBNPA_R1_Trimmed.fastq.gz --fuzzy https://drive.google.com/file/d/1EGUtqx3OKHlyeTem_A0omPijfRYnVfUd/edit
gdown -O E.coli_DBNPA_R2_Trimmed.fastq.gz --fuzzy https://drive.google.com/file/d/1Tl8sP5R6jUtrF5ukKkoXhRjOhl6n9sJK/edit
```
### Index reference database
- Use bowtie2 to index your reference genome to make it possible for you to search it
```{BASH}
bowtie2-build E.coli_K12.fasta K12_Ref
```
Command details  
`bowtie2-build` - command to build the indexed reference files  
`E.coli_K12.fasta` - Name of reference in `.fasta` format  
`K12_Ref` - name of the referenced index and where to put it.  

### Map reads your indexed reference database
- Use bowtie 2 to map your reads to your indexed reference genome
```{BASH}
bowtie2 -x K12_Ref -1 E.coli_DBNPA_R1_Trimmed.fastq.gz -2 E.coli_DBNPA_R2_Trimmed.fastq.gz -S DBNPA_map.sam
```
Command details

`bowtie2` - command to map reads to the indexed reference  
`-x` - option to specify the reference  
`K12_Ref`  - name of reference  
`-1` - option to specify the read 1 (forward reads)  
`TE.coli_DBNPA_R1_Trimmed.fastq.gz`  - name of read 1 (forward reads)  
`-2` - option to specify read 2 (reverse reads)  
`E.coli_DBNPA_R2_Trimmed.fastq.gz` - name of read 2 (reverse reads)  
`-S` - option to specify output file as a `.sam` file  
`DBNPA_map.sam` - name of file to be created as the output.  
- look at the last few lines your output `.sam` file  


