# Pre class reading

# Class notes
- What is a SNP?  
- How to identify SNPs?
- What is variant calling?  
- types of files `.sam`, `.bam`, `.bai`, `.vcf`

# In-class exercise
**Pipeline for this analysis**
1. Align the reads of each individual to a reference genome assembly using the aligner `bowtie2`.
1. Find positions that differ between each individual and the reference with the software `samtools` and `bcftools`.
1. Filter the SNP calls to produce a set of good-quality SNPs.
1. Visualise the alignments and the SNP calls in the genome browser `igv`.  

[Example to follow](https://wurmlab.github.io/genomicscourse/2016-SIB/practicals/population_genetics/map_call)