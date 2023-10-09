## Class overview

- Background on Binning Metagenomes
- Metabat2 Overview
- Metabat2 Practical

## Metagenome binning

### Navigate to the directory where your megahit assemblies and the mapping files are.
```{BASH}
cd scratch/InClass/Metagenome
```
Make a new directory for Metagenome Assembled Genomes (MAGs)
```{BASH}
mkdir MAGs
cd MAGs
```

### Download the .bam from mapping the cleaned reads against the assembled metagenome

```{BASH}
gdown -O Metagenome.bam --fuzzy https://drive.google.com/file/d/1y9CBPQMooAr0rB0etZRSZzILrQK8-vKA/edit
```
### Download the reference assembly

This file should match the final.contigs.fa file that you generated with Megahit
```{BASH}
gdown -O final.contigs.fa --fuzzy https://drive.google.com/file/d/1RmK-HgvPbeT8Ec8mUZt28hdFmsrY8nzh/edit 
```

### Calculate coverage from mapping file.
```{BASH}
jgi_summarize_bam_contig_depths --outputDepth depth.txt --pairedContigs paired.txt Metagenome.bam
```
Command Details
`jgi_summarize_bam_contig_depths` - command  
`--outputDepth depth.txt` - The file to put the contig by bam depth matrix  
`--pairedContigs paired.txt` - The file to output the sparse matrix of contigs which paired reads span  
`reference/*.bam` - Mapping files  

### Construct bins from mapping file and megahit contigs
```{BASH}
metabat -i final.contigs.fa -a depth.txt -o bins/bin_new --sensitive -v --saveTNF saved.tnf --saveDistance saved.gprob
```
`metabat` - command  
`-i final.contigs.fa` - input genome assembly
`-a depth.txt` - depth text from the mapping file
`-o bin_new` - prefix for bin outputs 
`--sensitive` -  Uses sensitive parameters for binning  
`-v` - Verbose output   
`--saveTNF saved.tnf` - TNF matrix for each contig in input  
`--saveDistance saved.gprob` - File to save (or load if exists) distance graph at lowest probability cutoff  

