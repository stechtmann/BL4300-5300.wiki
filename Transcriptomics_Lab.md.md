## Add the new packages

```{BASH}
conda install --name Applied_Genomics -c bioconda sra-tools htseq

## Set up the location for today's work

```{BASH}
cd /scratch_30_day_tmp/smtechtm/
mkdir RNASeq
cd RNASeq
```

## Download the data that we're using

```{BASH}
fasterq-dump SRR8394614
```

## Download Reference Sequence 
```{BASH}
wget https://raw.githubusercontent.com/stechtmann/BL4300-5300/master/data/In_class/GCF_000005845.2_ASM584v2_genomic.fna
```

## Index Reference Sequence
```{BASH}
bowtie2-build GCF_000005845.2_ASM584v2_genomic.fna E.coli_ref
```

## Clean reads using trimmomatic

```{BASH}
trimmomatic SE -phred33 SRR8394614.fastq SRR8394614_trimmed.fastq ILLUMINACLIP:/home/campus14/smtechtm/miniconda3/pkgs/trimmomatic-0.39-hdfd78af_2/share/trimmomatic/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
```

## Map Cleaned Reads to the reference

```{BASH}
bowtie2 -x E.coli_ref -U SRR8394614_trimmed.fastq -S SRR8394614_map.sam
```

## Download GFF file

```{BASH}
wget https://raw.githubusercontent.com/stechtmann/BL4300-5300/master/data/In_class/GCF_000005845.2_ASM584v2_genomic.gff
```
## Count reads mapped
```{BASH}
featureCounts -s 2 -a GCF_000005845.2_ASM584v2_genomic.gff -t CDS -g gene -o SRR8394614_counts.txt SRR8394614_map.sam 
```