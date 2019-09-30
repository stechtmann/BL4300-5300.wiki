# Pre-reading
[Genome Pipeline Overview](https://www.melbournebioinformatics.org.au/tutorials/tutorials/assembly/assembly-protocol/)
-  While some of these tools are different, this is a nice overview of the process.

# Class notes
- Review of quality scores
- Databases of raw data
- Quality assessment of raw data with FastQC
- Trimming Approaches
- Quality Trimming with cutadapt

# In class exercise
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
- [FastQC manual](https://dnacore.missouri.edu/PDF/FastQC_Manual.pdf)

## Part 2 - Quality Trimming
- Perform quality trimming with cutadapt
```BASH
cutadapt -q 20,20 -a CTGTCTCTTATACACATCTCCGAGCCCACGAGAC -A CTGTCTCTTATACACATCTGACGCTGCCGACGA -m 50 --max-n 0 -o T1_R1.cutadapt.fastq -p T1_R2.cutadapt.fastq T1_R1.fastq.gz T1_R2.fastq.gz
```
-q = specifies the minimum quality score (here we have use 20)  
-a = adaptor sequences for forward read ([Here](https://support.illumina.com/bulletins/2016/04/adapter-trimming-why-are-adapter-sequences-trimmed-from-only-the--ends-of-reads.html) is where you can find more information about Illumina adaptors. 
-A = adaptor sequence for reverse read  
-m = minimum length  
--max-n = maximum number of N calls allowed  
-o = forward output (because we gave paired inputs we will specify two outputs)  
-p = reverse output  

## Part 3 - Assess quality of the trimmed reads
- Assess the quality of your trimmed reads with fastQC  
