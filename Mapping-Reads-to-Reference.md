# Pre class reading
[bowtie2 paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3322381/)

# Install needed packages
- Install samtools and bcftools
```{BASH}
conda install samtools
conda install bcftools
```

# Class Notes
- Review of Alignments
- Reference based genome assembly
- Examples with bowtie

# In-Class Assignment
### Make new directory for today's work
- Navigate to `in_class_assignments` directory in `/scratch_30_day_tmp/username`
```{BASH}
mkdir mapping
```
### Download data
- Download a reference sequences for the Carboxydothermus hydrogenoformans Z2901 (CP000141.1)
```{BASH}
gdown.pl https://drive.google.com/file/d/1uoXQZeaismPEFe_rJjrkRdntDI0vBUNL/edit C.hydrogenoformans_Z2901.fasta
```     
- Download raw sequencing files for Carboxydothermus hydrogenoformans DSM6008 (SRR4095642)  
```{BASH}
gdown.pl https://drive.google.com/file/d/1_6i6DYCYAQFpEQOmZ_89TQWr86o5-lFC/edit C.hydro_6008_R1.fastq
gdown.pl https://drive.google.com/file/d/1JyizRZkyymBsAee3bk1Ju5FAsxoP1LWM/edit C.hydro_6008_R2.fastq
```

### Index reference database
- Use bowtie2 to index your reference genome to make it possible for you to search it
```{BASH}
bowtie2-build C.hydrogenoformans_Z2901.fasta C.hydro
```

### Map reads your indexed reference database
- Use bowtie 2 to map your reads to your indexed reference genome
```{BASH}
bowtie2 -x C.hydro -1 C.hydro_6008_R1.fastq -2 C.hydro_6008_R2.fastq -S 6008.sam
```

- look at the first few lines your output `.sam` file


