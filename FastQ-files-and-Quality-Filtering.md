# Pre class reading
[A field guide to genome sequencing](https://onlinelibrary.wiley.com/doi/epdf/10.1111/eva.12178)  

# Class notes  
- Anatomy of a `.fastq` file  
- Phred Scores  
- Sequencing artifacts  
- Types of quality trimming  
  - Hard cut  
  - Sliding window  

# In-class assignment

## Install important programs
See the [installing packages page](https://github.com/stechtmann/BL4300-5300/wiki/Installing-packages)

## Part 1 - Quality Assessment with FastQC
### Examine real data
- Navigate to your home directory  
- Make a new directory in the `in_class_assignments` directory called `trimming`
- change into the `trimming` directory
- Download `T1_S5_R1_L001.fastq.gz` from the google drive site  
```BASH
gdown.pl https://drive.google.com/file/d/1CbOF6-EY94qxbj7WFtseCGLwF2M9Suqz/edit T1_R1.fastq.gz
```
- Download `T1_S5_R2_L001.fastq.gz` from the google drive site  
```BASH
gdown.pl https://drive.google.com/file/d/1DP9-X5VbrEHbd4UWwDlhx79G72YVvDip/edit T1_R2.fastq.gz
```
### FastQC for quality assessment
- Use fastqc to assess the quality of these reads  
```BASH
fastqc T1_R2.fastq.gz
```
- Determine if this is a good quality sequencing run  

## Part 2 - Quality Trimming
- Perform quality trimming with cutadapt
```BASH
cutadapt -q 20,20 -a CTGTCTCTTATACACATCTCCGAGCCCACGAGAC -A CTGTCTCTTATACACATCTGACGCTGCCGACGA -m 50 --max-n 0 -o T1_R1.cutadapt.fastq -p T1_R2.cutadapt.fastq T1_R1.fastq.gz T1_R2.fastq.gz
```
-q = specifies the minimum quality score (here we have use 20)  
-a = adaptor sequences for forward read  
-A = adaptor sequence for reverse read  
-m = minimum length  
--max-n = maximum number of N calls allowed  
-o = forward output (because we gave paired inputs we will specify two outputs)  
-p = reverse output  

## Part 3 - Assess quality of the trimmed reads
- Assess the quality of your trimmed reads with fastQC  

