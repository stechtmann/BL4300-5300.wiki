## Class overview

- Background on Binning Metagenomes
- Metabat2 Overview
- Metabat2 Practical

## Metagenome binning

### Navigate to the directory where your megahit assemblies and the mapping files are.
```{BASH}
cd /scratch_30_day_tmp/smtechtm/de_novo_assembly/
```

### Calculate coverage from mapping file.
```{BASH}
jgi_summarize_bam_contig_depths --outputDepth depth.txt --pairedContigs paired.txt reference/*.bam
```
Command Details
`jgi_summarize_bam_contig_depths` - command  
`--outputDepth depth.txt` - The file to put the contig by bam depth matrix  
`--pairedContigs paired.txt` - The file to output the sparse matrix of contigs which paired reads span  
`reference/*.bam` - Mapping files  

### Construct bins from mapping file and megahit contigs
```{BASH}
mkdir bins
metabat -i megahit_out/final.contigs.fa -a reference/depth.txt -o bins/bin_new --sensitive -v --saveTNF saved.tnf --saveDistance saved.gprob
```
`metabat` - command  
`-i megahit_out/final.contigs.fa` - input genome assembly
`-a reference/depth.txt` - depth text from the mapping file
`-o bin_new` - prefix for bin outputs 
`--sensitive` -  Uses sensitive parameters for binning  
`-v` - Verbose output   
`--saveTNF saved.tnf` - TNF matrix for each contig in input  
`--saveDistance saved.gprob` - File to save (or load if exists) distance graph at lowest probability cutoff  

