# Background

Were working through sequences from the following [paper](https://journals.asm.org/doi/10.1128/AEM.00708-20?url_ver=Z39.88-2003&rfr_id=ori:rid:crossref.org&rfr_dat=cr_pub%20%200pubmed) looking at the impact of biocides on the expression of genes in E. coli 

# Experimental Design

## Hypothesis:

Hypothesis 1: Different classes of biocides result in differences in gene expression
Hypothesis 2: There will be distinct genes expressed early in biocide exposure relative to later time points.

## Treatments
1. Control
2. Benzalkonium chloride
3. Chlorhexidine	
4. Chlorophene
5. Glutaraldehyde
6. Hydrogen peroxide	
7. Ethanol
8. Isopropanol
9. Peracetic acid	
10. Povidone-iodine	
11. Sodium hypochlorite	

## Replicates
The samples were all collected in triplicates

## Sequencing Depth
The average sequencing depth was around 8,000,000 reads per sample.

# In class activity

## Add the new packages

```{BASH}
conda install --name RNASeq -c bioconda bowtie2 htseq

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
Index your reference genome/transcriptome using `bowtie2-build`

```{BASH}
bowtie2-build GCF_000005845.2_ASM584v2_genomic.fna E.coli_ref
```

## Clean reads using trimmomatic
If you've not already done so, you'll need to clean your reads and remove adapters using `trimmomatic`

```{BASH}
trimmomatic SE -phred33 SRR8394614.fastq SRR8394614_trimmed.fastq ILLUMINACLIP:/home/campus14/smtechtm/miniconda3/pkgs/trimmomatic-0.39-hdfd78af_2/share/trimmomatic/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
```

## Map Cleaned Reads to the reference

Using Bowtie2, map your cleaned reads against your indexed genome to produce a `.sam` file.

```{BASH}
bowtie2 -x E.coli_ref -U SRR8394614_trimmed.fastq -S SRR8394614_map.sam
```

## Download GFF file
You'll need an annotation file, this is something that you can download or is produced from prokka. This should be for your reference genome.

```{BASH}
wget https://raw.githubusercontent.com/stechtmann/BL4300-5300/master/data/In_class/GCF_000005845.2_ASM584v2_genomic.gff
```
## Count reads mapped
Using `htseq-count` count the reads that mapped to the CDS.
```{BASH}
htseq-count -t CDS -i gene SRR8394614_map.sam GCF_000005845.2_ASM584v2_genomic.gff > SRR8394614_count.txt
```
Import the htseq-count outputs following http://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html#htseq-count-input