# Get the data
1. Download the assembly for *Carboxydothermus hydrogenoformans* Z2901 from NCBI using the NCBI e-utilities accession number CP000141.1
1. Download the raw sequencing reads for *Carboxydothermus ferrireducens* from the google drive
```{BASH}
Link for R1 - https://drive.google.com/file/d/1PWWO5wVRRThLBXXEZjyWZHIb9udVcnCS/edit
Link for R1 - https://drive.google.com/file/d/1mZFvpSIctuBihkOlQX9vhrkxng3cRmvK/edit
```


# Map reads to the reference.
1. Use bowtie2 to map the raw sequencing reads to the reference (Z2901).

# Extracting information from the mapped reads
1. Use `samtools` to answer the following questions
  - What percentage of the reads mapped to the reference genome?
  - What percentage of reads did not map to the reference genome  
2. Identify variants
  - Determine the number of SNPs between *C. hydrogenoformans* Z2901 and *C. ferrireducens*
3. Use `samtools` to create a consensus `.fasta` file for the assembled genome
  -  How many contigs are there in the reference-based assembly
4. Include the commands that you've run as part of a github Repo