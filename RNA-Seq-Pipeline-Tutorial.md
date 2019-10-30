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
STAR --genomeDir GENOME_data/star --readFilesCommand zcat \
--readFilesIn RNASEQ_data/GM12878.rep1.R1.fastq.gz RNASEQ_data/GM12878.rep1.R2.fastq.gz \
--outSAMtype BAM SortedByCoordinate --outSAMunmapped Within \
--twopassMode Basic --outFilterMultimapNmax 1 --quantMode TranscriptomeSAM \
--outFileNamePrefix "RNASEQ_data/star_GM12878_rep1/"
```

## Counting transcripts with RSEM
```{BASH}
/home/ycl6/tools/RSEM/rsem-calculate-expression --bam --no-bam-output \
--paired-end --forward-prob 0 \
RNASEQ_data/star_GM12878_rep1/Aligned.toTranscriptome.out.bam \
GENOME_data/rsem/GRCh38 RNASEQ_data/rsem_GM12878_rep1/rsem >& \
RNASEQ_data/rsem_GM12878_rep1/rsem.log
```
