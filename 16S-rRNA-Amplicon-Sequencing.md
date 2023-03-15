# Pre-class Exercise

### Download data
Create a directory for `16S_Seq`

Download and unzip this [data directory](http://www.mothur.org/w/images/d/d6/MiSeqSOPData.zip) into the `16S_Seq` directory (You need to clear off some of the old space for this.  Best way to do this would to be to remove some of the old miniconda environments from your home directory to free up space).

Download the taxonomic dataset from SILVA into the `16S_Seq` directory.  
[Taxa training set](https://zenodo.org/record/1172783/files/silva_nr_v132_train_set.fa.gz?download=1)  
[Taxa Assignment](https://zenodo.org/record/1172783/files/silva_species_assignment_v132.fa.gz?download=1)  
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
path <- "~/MiSeq_SOP" # CHANGE ME to the directory containing the fastq files after unzipping.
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

```{R}
errF <- learnErrors(filtFs)
errR <- learnErrors(filtRs)
plotErrors(errF, nominalQ=TRUE)
```
### Calling ASVs
```{R}
dadaFs <- dada(filtFs, err=errF)
dadaRs <- dada(filtRs, err=errR)
```
Check to see if it worked
```{R}
dadaFs[[1]]
```

### Merging Reads
```{R}
mergers <- mergePairs(dadaFs, filtFs, dadaRs, filtRs, verbose=TRUE)
head(mergers[[1]])
```
Construct the sequence table
```{R}
seqtab <- makeSequenceTable(mergers)
dim(seqtab)
```
### Removing Chimeras
```{R}
seqtab.nochim <- removeBimeraDenovo(seqtab, method="consensus", verbose=TRUE)
dim(seqtab.nochim)
```
Calculate the percentage of chimeras
```{R}
sum(seqtab.nochim)/sum(seqtab)
```
### Assigning Taxonomy
```{R}
taxa <- assignTaxonomy(seqtab.nochim, "silva_nr_v132_train_set.fa.gz")
taxa <- addSpecies(taxa, "silva_species_assignment_v132.fa.gz")
taxa.print <- taxa # Removing sequence rownames for display only
rownames(taxa.print) <- NULL
head(taxa.print)
```

### Assigning Taxonomy on the server
This is the code for assigning taxonomy using the Techtmann lab server.  
```{R}
taxa <- assignTaxonomy(seqtab.nochim, "/data/home/sharedDatabases/Silva/silva_nr99_v138.1_train_set.fa.gz")
taxa.print <- taxa # Removing sequence rownames for display only
rownames(taxa.print) <- NULL
head(taxa.print)
```
