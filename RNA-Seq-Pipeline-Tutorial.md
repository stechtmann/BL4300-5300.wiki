# Before class
## Create and RNASeq environment
```{BASH}
conda create -n RNASeq STAR rsem
```
## Make an RNASeq directory in the in_class_assignments folder
```{BASH}
cd scratch/in_class_assignments
mkdir RNASeq
```
## Download the quality controlled raw reads and the indexed reference genome

### Reads
```{BASH}
wget 
```
### Genome index
```{BASH}
wget
```

# Class notes
- How to index a reference with a .gtf
- Mapping exercise
- Counting transcripts
- Counts table

# In class activity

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

## Counting transcripts with RSEM
```{BASH}
rsem-calculate-expression --bam --no-bam-output --paired-end --forward-prob 0 GM12872.1Aligned.toTranscriptome.out.bam rsem/GRCh38 out >& rsem.log
```
