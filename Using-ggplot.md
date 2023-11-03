## Overview

### Generalized ggplot command

```{R}
ggplot(data = data, aes(x = x_value, y=y_value)+
geom()
```

### Data

We're going to be working with the same dataset that was generated with dada2.  
Here are the R data files for the taxa table and the ASV table from that dataset.

[Taxa file](https://github.com/stechtmann/BL4300-5300/raw/master/data/In_class/seqtab.nochim.RDS)  
[ASV table](https://github.com/stechtmann/BL4300-5300/raw/master/data/In_class/seqtab.nochim.RDS)  
[Metadata file](https://github.com/stechtmann/BL4300-5300/raw/master/data/In_class/sampled_data.csv)  

Download all of these files into the `16S_Seq` directory

### Open your libraries
```{R}
library(tidyverse)
library(dada2)
library(phyloseq)
```

### Import data into R

Import the R data file for the ASV table
```{R}
seqtab.nochim<-readRDS("seqtab.nochim.RDS")
```

Import the taxa table
```{R}
taxa<-readRDS("taxa.RDS")
```

Import the metadata file
```{R}
samdf<-read_csv("sampled_data.csv")
```

### Make a phyloseq object

Phyloseq is a library of programs that can be used for analyzing microbiome data. This includes packages for summarizing data as well as graphing data. Phyloseq will wrap many of the packages from dplyr and works very well with the tidyverse packages.

```{R}
ps <- phyloseq(otu_table(seqtab.nochim, taxa_are_rows=FALSE), 
               sample_data(samdf), 
               tax_table(taxa))
```

You can also use phyloseq to filter samples from your dataset that are not needed.
```{R}
ps <- prune_samples(sample_names(ps) != "Mock", ps) # Remove mock sample
```

Because ASVs are grouped by sequences, the names for each one of your ASVs in this table are the actual sequences of the 16S rRNA. Since this is important information, but is not needed we are going to use phyloseq to extract the sequences and then add them back to our phyloseq object as sequences.

#### Extract the DNA sequences
```{R}
dna <- Biostrings::DNAStringSet(taxa_names(ps))
```
Biostrings is a package that will allow us to save data in a form that understood by R to be DNA sequences and not just character data.

#### label the sequences with the taxonomy that they were assigned.
```{R}
names(dna) <- taxa_names(ps)
```

#### Add the DNA back to the phyloseq object
```{R}
ps <- merge_phyloseq(ps, dna)
```
#### Remove the sequences from the ASV table.

```{R}
taxa_names(ps) <- paste0("ASV", seq(ntaxa(ps)))
```

### Preparing the data to plot.

Now that we have our phyloseq object we are going to summarize our data based on the taxonomic assignments. This will allow us to test some hypotheses. In our project for today, we are interested in testing a couple of hypotheses.  

1. The community composition between mice at early time points is distinct from mice at later time points.   
2. The abundance of Bacteriodetes and Firmicutes is distinct between early and late time points.  
3. The diversity of organisms in the mouse microbiome changes between early and late time points.  

in order to test these hypotheses we need to wrangle our data into form that can be used for data visualization.

### Summarize data at the level of Genus
```{R}
genusabundance <- ps %>%
  tax_glom(taxrank = "Genus")%>%                     # agglomerate at phylum level
  transform_sample_counts(function(x) {x/sum(x)} ) %>% # Transform to rel. abundance
  psmelt()%>%                                         # Melt to long format
  arrange(Genus) 
```

this command does a number of things.
`tax_glom(taxrank = "Genus")` - group together taxa from the same genus.  
`transform_sample_counts(function(x) {x/sum(x)} )` - normalize your data by relative abundance.  
`psmelt()` - Reorganize your data into a long form.  
`arrange(Genus)` - Reorder the file to group genera together.  

### Extract the data for those two phyla that we're interested in testing
```{R}
Bact<-genusabundance%>%
  filter(Phylum=="Bacteroidota"|Phylum=="Firmicutes")
```

### Exploring the data with a histogram

Histograms is a representation of the distribution of the data.

To make a histogram in ggplot
```{R}
ggplot(data=Bact, aes(Abundance))+
  geom_histogram(bins=30)
```
the `bins` is how many groups is the data groups into

### Summarizing the data

To see if there is a difference in the mean abundance we will summarize the data and then plot the mean abundance.

#### Summarize the data by calculating the mean abundance.
```{R}
diff_summary <- Bact %>%
  group_by(Phylum,When)%>%
  summarize(mean_Abund = mean(Abundance, na.rm = TRUE),
            sd_Abund = sd(Abundance, na.rm = TRUE))
```            
#### Plot the mean abundance as a point plot
```{R}
ggplot(data=diff_summary, aes (x= Phylum, y = mean_Abund))+
  geom_point()
```
This is a very basic plot so we can do things like color the points if we want to.

```{R}
ggplot(data=diff_summary, aes (x= Phylum, y = mean_Abund))+
  geom_point(aes(color=Phylum))
```
### Plot the mean data as a bar plot

```{R}
ggplot(data=diff_summary, aes (x= Phylum, y = mean_Abund))+
  geom_bar(stat = "identity", aes(color = Phylum, fill = Phylum))
```

## Explore the distribution in the full dataset

Let's explore the difference across the whole dataset by creating box and whisker plot. In this plot we are going to use When as our x-variable and plot abundance as our y variable. Because we have multiple phyla, ggplot will automatically draw box and whisker plots for each phylum.

```{R}
ggplot(Bact)+
  geom_boxplot(aes(x=When, y=Abundance, color=Phylum))
```
You can also layer on top of this the points
```{R}
ggplot(Bact)+
  geom_boxplot(aes(x=When, y=Abundance, color=Phylum))+
  geom_point()
```
If you don't like the points overlaying you can plot this as a jitter
```{R}
ggplot(data = diff, aes (x=spcode, y=Abund.n))+
  geom_boxplot()+
  geom_jitter()
```
## Looking at correlation study.

In Buzzard et al they made a plot of total biomass versus stand age to examine the relationship between the two.  Let's recreate this plot in ggplot.

### Generate data
```{R}
age_biomass<-Buzzard_clean2%>%
  select(age, biomass, Abund.n,basal.area)%>%
  group_by(age)%>%
  summarize(total_biomass=sum(biomass,na.rm = TRUE),
            total_Abund=sum(Abund.n, na.rm = TRUE),
            total_area=sum(basal.area, na.rm = TRUE))
```

### Plot a point plot of age versus 

```{R}
ggplot(data = age_biomass, aes(x=age, y= total_biomass))+
  geom_point()
```

### Add some more detail by including area and abundance in the data.
```{R}
ggplot(data = age_biomass, aes(x=age, y= total_biomass))+
  geom_point(aes(color=total_area, size=total_Abund))
```
