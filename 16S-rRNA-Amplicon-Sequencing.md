# Pre-class Exercise

### Download data
Create a directory for `16S_Seq` in your desktop

Download and unzip the [data](https://mothur.s3.us-east-2.amazonaws.com/wiki/miseqsopdata.zip) into the `16S_Seq` directory.

Download the taxonomic dataset from SILVA into the `16S_Seq` directory.  
[Taxa training set](https://zenodo.org/records/4587955/files/silva_nr99_v138.1_train_set.fa.gz?download=1)  
[Species Assignment](https://zenodo.org/records/4587955/files/silva_species_assignment_v138.1.fa.gz?download=1)  
[SILVA License](https://zenodo.org/record/1172783/files/SILVA_LICENSE?download=1)  



### Install packages
```{R}
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("dada2")
BiocManager::install("phyloseq")
```

# Class notes 
-  Metagenomics(16S rRNA versus shotgun)
-  Chimeras
-  Binning reads
-  Taxonomic Classification
-  The dada2 workflow

# In Class Exercise

### Read data into R
Tell R where your data directory is
```{R}
library(dada2)
```
Set your working directory as the Desktop

```{R}
path <- "16S_Seq/MiSeq_SOP" # CHANGE ME to the directory containing the fastq files after unzipping.
list.files(path)
```
Make objects that point to your reads  
-  Forward and reverse fastq filenames have format: SAMPLENAME_R1_001.fastq and SAMPLENAME_R2_001.fastq
```{R}
fnFs <- sort(list.files(path, pattern="_R1_001.fastq", full.names = TRUE))
fnRs <- sort(list.files(path, pattern="_R2_001.fastq", full.names = TRUE))
```
Make another object that containts sample names, assuming filenames have format: SAMPLENAME_XXX.fastq
```{R}
sample.names <- sapply(strsplit(basename(fnFs), "_"), `[`, 1)
```
### Quality Assessment
```{R}
plotQualityProfile(fnFs[1:2])
plotQualityProfile(fnRs[1:2])
```
### Quality Filtering and Trimming
Place filtered files in filtered/ subdirectory
```{R}
filtFs <- file.path(path, "filtered", paste0(sample.names, "_F_filt.fastq.gz"))
filtRs <- file.path(path, "filtered", paste0(sample.names, "_R_filt.fastq.gz"))
names(filtFs) <- sample.names
names(filtRs) <- sample.names
```

Run the trimming command
```{R}
out <- filterAndTrim(fnFs, filtFs, fnRs, filtRs, truncLen=c(240,160),
              maxN=0, maxEE=c(2,2), truncQ=2, rm.phix=TRUE,
              compress=TRUE) # On Windows set multithread=FALSE
```
-  truncLen - cut to the specified length (forward,reverse)
-  maxN - maximum ambiguous bases
-  maxEE - maximum expected errors in each read (forward,reverse)
-  truncQ - truncate if quality decreases below
-  rm.phix - remove reads that are from internal standard phiX

### Learning Error Rates and Correcting Error Rates

The dada2 algorithm works by learning error rates and then correcting error rates prior to assigning amplicon sequence variants (ASV).  the `learnErrors` command will learn the error rates for reads. This data is used to correct error rates during ASV assignment.

```{R}
errF <- learnErrors(filtFs)
errR <- learnErrors(filtRs)
plotErrors(errF, nominalQ=TRUE)
```
### Calling ASVs

The dada2 algorithm works through clustering reads that are 100% identical together into groups meant to represent taxonomic groups. In order for this process to work, you need to correct errors prior to clustering.  The `dada` command is the main command in the dada2 package.

```{R}
dadaFs <- dada(filtFs, err=errF)
dadaRs <- dada(filtRs, err=errR)
```
Check to see if it worked
```{R}
dadaFs[[1]]
```

### Merging Reads

Up to this point in the we have treated the forward (R1) and reverse (R2) reads separately. Since the R1 and R2 are from the same molecule we can merge these reads to assemble them into a longer segment of the 16S rRNA fragment.

```{R}
mergers <- mergePairs(dadaFs, filtFs, dadaRs, filtRs, verbose=TRUE)
head(mergers[[1]])
```
### Construct the sequence table

```{R}
seqtab <- makeSequenceTable(mergers)
dim(seqtab)
```
### Removing Chimeras

Chimeras are artefacts caused by PCR amplifying similar sequences from different organisms in the same tube of DNA. These can artificially increase the diversity that is observed and must be removed prior to downstream analyses.

```{R}
seqtab.nochim <- removeBimeraDenovo(seqtab, method="consensus", verbose=TRUE)
dim(seqtab.nochim)
```
Calculate the percentage of chimeras
```{R}
sum(seqtab.nochim)/sum(seqtab)
```
### Assigning Taxonomy

A this point in the pipeline, our clusters are defined by sequences. We will assign taxonomy to each ASV we will the SILVA database.


```{R}
taxa <- assignTaxonomy(seqtab.nochim, "16S_Seq/silva_nr99_v138.1_train_set.fa.gz", multithread=TRUE)
taxa <- addSpecies(taxa, "16S_Seq/silva_species_assignment_v138.1.fa.gz")
taxa.print <- taxa # Removing sequence rownames for display only
rownames(taxa.print) <- NULL
head(taxa.print)
```
