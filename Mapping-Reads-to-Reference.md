# Pre class reading
[bowtie2 paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3322381/)

# Class Notes
- Review of Alignments
- Reference based genome assembly
- Examples with bowtie

# In-Class Assignment

## Using `scratch`
We're going to making `.sam` files today. These are Sequence Alignment and Mapping files.  They are very large files. All of us have a limit on the storage that we have in our home directory. So as to not max out this storage we will be working on a portion of the server that doesn't have the same size limitations.

This portion of collossus is known as the scratch space.  It can be found at
```{BASH}
/scratch_30_day_tmp/USERNAME/
```

For today's class let's copy the `de_novo_assembly` directory over to the scratch space.

```{BASH}
cp -r Metagenome/de_novo_assembly /scratch_30_day_tmp/smtechtm/Assembly/
```

### Make new directory for today's work
- Navigate to `Metagenome/de_novo_assembly/` directory 
```{BASH}
cd /scratch_30_day_tmp/smtechtm/Assembly/
mkdir reference
```
### Make sure the data is in the directory
- We're going to use our de novo assembly of our metagenome as the reference.  This should be in the `megahit_out` directory and is called `final.contigs.fa`
- We're going to use the cleaned reads that you have cleaned using trimmomatic as a reads

### Index reference database
- Use bowtie2 to index your reference genome to make it possible for you to search it
```{BASH}
bowtie2-build megahit_out/final.contigs.fa reference/M1_denov
```

### Map reads your indexed reference database
- Use bowtie 2 to map your reads to your indexed reference genome
```{BASH}
bowtie2 -x reference/M1_denov -1 M1_paired_R1.fq.gz -2 M1_paired_R2.fq.gz -S reference/M1_map.sam
```

- look at the last few lines your output `.sam` file


