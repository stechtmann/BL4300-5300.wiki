
# Get the data
1. Download the assembly for *Carboxydothermus hydrogenoformans* Z2901 from NCBI using the NCBI e-utilities accession number CP000141.1
     - The installation of miniconda may have affected the installation of e-utilities.  If you run into problems with efetch, you can run the following command to install e-utilities with conda
```{BASH}
conda install entrez-direct
```
1. Download the raw sequencing reads for *Carboxydothermus ferrireducens* from the google drive
```{BASH}
Link for R1 - https://drive.google.com/file/d/1PWWO5wVRRThLBXXEZjyWZHIb9udVcnCS/edit
Link for R1 - https://drive.google.com/file/d/1mZFvpSIctuBihkOlQX9vhrkxng3cRmvK/edit
```
# Map reads to the reference.
1. Use bowtie2 to map the raw sequencing reads to the reference (Z2901).
# Quality Assessment/Control
1. Use Fastq to assess the quality of each of these files.
    - Were these reads of high quality?
    - Was trimming required?
2. Use cutadapt to remove adaptors
    - How many reads contained adaptors for each file?
# Extracting information from the mapped reads
1. Use bowtie2 to map the C. ferrireducens read to the reference.
    - What percentage of the reads mapped to the reference genome?
    - What percentage of reads did not map to the reference genome?  
2. Include the commands that you've run as part of a github Repo
## Upload a document to the canvas page that contains the following
1. The answer to the above questions.
1. The link to the github repo.