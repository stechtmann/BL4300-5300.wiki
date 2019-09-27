# Pre class reading
[bowtie2 paper](https://www.nature.com/articles/nmeth.19230)

# Class Notes
- Review of Alignments
- Reference based genome assembly
- Alignment on a large scale
  - Burrows-Wheeler Transformation  
  - FM transformation
- Examples with bowtie

# In-Class Assignment
*Download data*
- Download a reference sequences for the Carboxydothermus hydrogenoformans Z2901 (CP000141.1)     
- Download raw sequencing files for Carboxydothermus hydrogenoformans DSM6008 (SRR4095642)  

*Index reference database*
- Use bowtie2 to index your reference genome to make it possible for you to search it
```{BASH}
bowtie-build C.hydro
```

*Map reads your indexed reference database*
- Use bowtie 2 to map your reads to your indexed reference genome
```{BASH}
bowtie2 -x C.hydro -1 DSM6008_R1.fastq.gz -2 DSM6008_R2.fastq.gz b DSM6008.bam s DSM6008.sam
```

- look at the first few lines your output `.sam` file
