# Class notes

- Microbial Diversity analysis
- Alpha diversity
- Beta diversity
- Taxonomic diversity
- Differential Abundance analysis

# In class activity

## Extract metadata information from sequence file names

```{R}
samples.out <- rownames(seqtab.nochim)
subject <- sapply(strsplit(samples.out, "D"), `[`, 1)
gender <- substr(subject,1,1)
subject <- substr(subject,2,999)
day <- as.integer(sapply(strsplit(samples.out, "D"), `[`, 2))
samdf <- data.frame(Subject=subject, Gender=gender, Day=day)
samdf$When <- "Early"
samdf$When[samdf$Day>100] <- "Late"
rownames(samdf) <- samples.out
```

## Construct a phyloseq object
#### Read everything into phyloseq format
```{R}
ps <- phyloseq(otu_table(seqtab.nochim, taxa_are_rows=FALSE), 
               sample_data(samdf), 
               tax_table(taxa))
ps <- prune_samples(sample_names(ps) != "Mock", ps) # Remove mock sample
```
#### Make headers nicer for phyloseq
```{R}
dna <- Biostrings::DNAStringSet(taxa_names(ps))
names(dna) <- taxa_names(ps)
ps <- merge_phyloseq(ps, dna)
taxa_names(ps) <- paste0("ASV", seq(ntaxa(ps)))
ps
```

## Alpha diversity

```{R}
plot_richness(ps, x="Day", measures=c("Shannon", "Simpson"), color="When")
```

## Beta diversity (PCoA)

#### Transform data to proportions as appropriate for Bray-Curtis distances
```{R}
ps.prop <- transform_sample_counts(ps, function(otu) otu/sum(otu))
```

#### Perform PCoA ordination
```{R}
ord.pcoa.bray <- ordinate(ps.prop, method="PCoA", distance="bray")
```
#### Plot
```{R}
plot_ordination(ps.prop, ord.pcoa.bray, color="When", title="Bray PCoA")
```

## Taxonomic Diversity
#### Extract the 20 most abundant ASVs
```{R}
top20 <- names(sort(taxa_sums(ps), decreasing=TRUE))[1:20]
```
#### Transform counts to relative abundance
```{R}
ps.top20 <- transform_sample_counts(ps, function(OTU) OTU/sum(OTU))
```
#### Extract the relative abundance for the top 20 ASVs
```{R}
ps.top20 <- prune_taxa(top20, ps.top20)
```
#### Plot taxa plot for top 20
```{R}
plot_bar(ps.top20, x="Day", fill="Family") + facet_wrap(~When, scales="free_x")
```


