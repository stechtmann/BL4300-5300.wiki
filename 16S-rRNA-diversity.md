# Class notes

- Microbial Diversity analysis
- Alpha diversity
- Beta diversity
- Taxonomic diversity
- Differential Abundance analysis

# In class activity

## Import files

```{R}
taxa<-readRDS("taxa.RDS")
seqtab.nochim<-readRDS(seqtab.nochim.RDS)
samdf<-read_csv("metadata.csv")
```

## Construct a phyloseq object
#### Read everything into phyloseq format
```{R}
ps <- phyloseq(otu_table(seqtab.nochim, taxa_are_rows=FALSE), 
               sample_data(samdf), 
               tax_table(taxa))
```
#### Make headers nicer for phyloseq
```{R}
dna <- Biostrings::DNAStringSet(taxa_names(ps))
names(dna) <- taxa_names(ps)
ps <- merge_phyloseq(ps, dna)
taxa_names(ps) <- paste0("ASV", seq(ntaxa(ps)))
ps
```

## Clean the phyloseq object

### Trim out samples with low numbers of reads
This is an important step to remove samples that might be biased based on their low numbers of sequences.

### Plot rarefaction curves
To get an idea of how much sequencing is needed for accurate assessment of diversity, plot rarefaction curves for your dataset. Rarefaction curves will allow you to determine if a sequencing depth will provide sufficient coverage for accurate diversity assessement. If the vast majority of samples didn't sequence deeply enough to rarefy at a good depth, it may be necessary to balance cutting samples or choosing a lower depth for rarefaction that allows you to keep more samples.

```{R}
rarecurve(t(otu_table(ps)), step=50, cex=0.5)
```

### Remove samples with less than the desired number of reads (1000 in this examples)
```{R}
samplesover1000_all <- subset_samples(phyloseq_object_all, sample_sums(phyloseq_object_all) > 1000)
```

Check to make sure that the fewest number of reads in a sample is more than 1000
```{R}
min(sample_sums(samplesover1000_all))
```
### Clean up ASVs with no counts after sample removal.
The removal of samples with low sequence counts can some times result in some ASVs having no counts because those ASVs were only found in the samples with low sequence counts.

### Check if there are OTUs with no counts, if so how many?

```{R}
any(taxa_sums(samplesover1000_all) == 0)
sum(taxa_sums(samplesover1000_all) == 0)
```
### Remove taxa with no counts
```{R}
prune_samplesover1000_all <- prune_taxa(taxa_sums(samplesover1000_all) > 0, samplesover1000_all)
any(taxa_sums(prune_samplesover1000_all) == 0)
```

## Rarefy the remaining samples to the minimum number of reads in the samples.
To normalize the data for comparison, we will rarefy the remaining samples to the minimum number of reads in the data set.

```{R}
rarefy_samplesover1000_all <- rarefy_even_depth(prune_samplesover1000_all, rngseed= 81, sample.size = min(sample_sums(prune_samplesover1000_all)))
```

### Check and record the number of sequences used in rarefying
```{R}
min(sample_sums(prune_samplesover1000_all))
```

## Remove unwanted taxonomic groups.
Often our analyses are only interested in some groups. Here we show the code to keep only bacteria in our analysis and remove mitochondria and chloroplasts from the dataset.

```{R}
justbacteria <- rarefy_samplesover1000_all %>%
  subset_taxa(
    Kingdom == "Bacteria" &                   #only bacteria
      Family  != "mitochondria" &             #filter out mitochondria
      Class   != "Chloroplast"                #filter out chloroplasts
  )
```

## Basic Alpha diversity


## Determine alpha diversity and richness/eveness for samples.

### Calculate alpha diversity
```{R}
alpha<-estimate_richness(justbacteria)
```
### Move sample IDs to column
```{R}
alpha<-alpha%>%
  rownames_to_column(var="SampleID")
```
### Export sample data
```{R}
sample<-justbacteria@sam_data
```

### Merge sample data and alpha diversity
```{R}
joined<-full_join(alpha,sample)
```

## Plot diversity
```{R}
ggplot(joined2,aes(x=Sample_Type, y=Observed))+
  geom_boxplot()+
  geom_jitter(aes(color=Sample_Type), shape=16, position=position_jitter(0.1),size=4) 
```

## Basic Beta diversity (PCoA)

#### Transform data to proportions as appropriate for Bray-Curtis distances
```{R}
ps.prop <- transform_sample_counts(justbacteria, function(otu) otu/sum(otu))
```

#### Perform PCoA ordination
```{R}
ord.pcoa.bray <- ordinate(ps.prop, method="PCoA", distance="bray")
```
#### Plot
```{R}
plot_ordination(ps.prop, ord.pcoa.bray, color="Station", title="Bray PCoA")
```

## Taxonomic Diversity

SEE https://github.com/lgschaer/tutorials/blob/main/README.md

## Differential Abundance with DESeq2

### Subset samples
```{R}
KGB_ps<-subset_samples(ps, Port == "Keweenaw" | Port == "Green_Bay")

### Convert phyloseq to DESeq 
```{R}
diagdds = phyloseq_to_deseq2(ps, ~ Port)
```

### Perform differential abundance with DESeq2
```{R}
gm_mean = function(x, na.rm=TRUE){
  exp(sum(log(x[x > 0]), na.rm=na.rm) / length(x))
}

geoMeans = apply(counts(diagdds), 1, gm_mean)

diagdds <- estimateSizeFactors(diagdds, geoMeans = geoMeans)
diagdds <- DESeq(diagdds, test="Wald", fitType="parametric")
```

### Extract significant results

```{R}
res = results(diagdds, cooksCutoff = FALSE)
alpha = 0.01
sigtab = res[which(res$padj < alpha), ]
sigtab = cbind(as(sigtab, "data.frame"), as(tax_table(kostic)[rownames(sigtab), ], "matrix"))
head(sigtab)
```

## Differential abundance analysis MicrobiomeMarker

## Install package
```{R}
install.packages("remotes")
remotes::install_github("yiluheihei/microbiomeMarker")
```

## Running Differential Abundance Analysis
https://www.bioconductor.org/packages/release/bioc/vignettes/microbiomeMarker/inst/doc/microbiomeMarker-vignette.html