# Pre class reading
[bowtie2 paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3322381/)

# Class Notes
- Review of Alignments
- Reference based genome assembly
- Examples with bowtie

# In-Class Assignment

## Change into the scratch InClass directory

```{BASH}
cd scratch/InClass/Metagenome
```
### Make new directory for today's work

```{BASH}
mkdir reference
```
### Make sure the data is in the directory
- We're going to use our de novo assembly of our metagenome as the reference.  This should be in the `M1_megahit` directory and is called `final.contigs.fa`
- We're going to use the cleaned reads that you have cleaned using fastp as a reads

### Index reference database
- Use bowtie2 to index your reference genome to make it possible for you to search it
```{BASH}
bowtie2-build de_novo_assembly/M1_megahit/final.contigs.fa reference/M1_denov
```
Command details  
`bowtie2-build` - command to build the indexed reference files  
`M1_megahit/final.contigs.fa` - Name of reference in `.fasta` format  
`reference/M1_denov` - name of the referenced index and where to put it.  

### Map reads your indexed reference database
- Use bowtie 2 to map your reads to your indexed reference genome
```{BASH}
bowtie2 -x reference/M1_denov -1 Trimming/Metagenome_R1_trimmed.fastq.gz -2 Trimming/Metagenome_R2_trimmed.fastq.gz -S reference/M1_map.sam
```
Command details

`bowtie2` - command to map reads to the indexed reference  
`-x` - option to specify the reference  
`reference/M1_denov`  - name of reference  
`-1` - option to specify the read 1 (forward reads)  
`Trimming/Metagenome_R1_trimmed.fastq.gz`  - name of read 1 (forward reads)  
`-2` - option to specify read 2 (reverse reads)  
`Trimming/Metagenome_R2_trimmed.fastq.gz` - name of read 2 (reverse reads)  
`-S` - option to specify output file as a `.sam` file  
`reference/M1_map.sam` - name of file to be created as the output.  
- look at the last few lines your output `.sam` file  


