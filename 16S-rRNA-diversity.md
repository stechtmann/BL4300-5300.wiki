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

## Basic Alpha diversity

```{R}
plot_richness(ps, x="Day", measures=c("Shannon", "Simpson"), color="When")
```

## Basic Beta diversity (PCoA)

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
plot_ordination(ps.prop, ord.pcoa.bray, color="Station", title="Bray PCoA")
```

## Taxonomic Diversity


