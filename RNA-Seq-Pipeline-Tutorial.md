# Before class
## Tutorial model.
A lot of this tutorial is borrowed from a larger tutorial - https://ycl6.gitbooks.io/rna-seq-data-analysis/rna-seq_analysis_workflow.html  
## Create and RNASeq environment
```{BASH}
conda create -n RNASeq STAR rsem
```
## Make an RNASeq directory in the in_class_assignments folder
```{BASH}
cd scratch/in_class_assignments
mkdir RNASeq
cd RNASeq
```
## Download the quality controlled raw reads and the indexed reference genome

### Reads
```{BASH}
wget https://www.encodeproject.org/files/ENCFF001RFH/@@download/ENCFF001RFH.fastq.gz -O GM12878.rep1.R1.fastq.gz
wget https://www.encodeproject.org/files/ENCFF001RFG/@@download/ENCFF001RFG.fastq.gz -O GM12878.rep1.R2.fastq.gz 
```
### Genome index
```{BASH}
wget http://ftp.ensembl.org/pub/release-86/gtf/homo_sapiens/Homo_sapiens.GRCh38.86.gtf.gz
gunzip Homo_sapiens.GRCh38.86.gtf.gz
wget http://ftp.ensembl.org/pub/release-86/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz
gunzip Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz
```

# Class notes
- How to index a reference with a .gtf
- Mapping exercise
- Counting transcripts
- Counts table

# In class activity

## Make genome index
```{BASH}
conda activate RNASeq
mkdir star
STAR --runMode genomeGenerate --genomeDir star --genomeFastaFiles Homo_sapiens.GRCh38.dna.primary_assembly.fa --sjdbGTFfile Homo_sapiens.GRCh38.86.gt

## Mapping with STAR
```{BASH}
STAR --genomeDir star --readFilesCommand zcat --readFilesIn GM12878.1.R1.fastq.gz GM12878.1.R2.fastq.gz --outSAMtype BAM SortedByCoordinate --outSAMunmapped Within --twopassMode Basic --outFilterMultimapNmax 1 --quantMode TranscriptomeSAM --outFileNamePrefix "GM12872.1"
```
Notes
-  `genomeDir` - Directory where you reference genome is
-  `readFilesCommand` - Notes on how to process the read files (in this case use zcat to unzip them)
-  `readFilesIn` - The forward and reverse reads
-  `outSAMtype` - Type of output file
-  `outSAMunmapped` - output unmapped reads within the main SAM file
-  'twopassMode' - Use two pass mapping for better mapping of intron junctions.
-  `outFilterMultimapNmax` - max number of multiple alignments allowed for a read
-  `quantMode` - output SAM/BAM alignments to transcriptome into a separate file
-  `outFileNamePrefix` - name for output file


## Make reference for rsem transcript counting.
```
mkdir rsem
rsem-prepare-reference --gtf Homo_sapiens.GRCh38.86.gtf Homo_sapiens.GRCh38.dna.primary_assembly.fa rsem/GRCh38
```
## Counting transcripts with RSEM
```{BASH}
rsem-calculate-expression --bam --no-bam-output --paired-end --forward-prob 0 GM12872.1Aligned.toTranscriptome.out.bam rsem/GRCh38 out >& rsem.log
```
