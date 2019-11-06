# Useful resources
[R for Data Science](https://r4ds.had.co.nz/)
[R Graphics Cookbook](http://www.cookbook-r.com/Graphs/)

# Class Notes
- Differential Gene
- Stats for differential gene expression
- Tidy verse

# In class activity
### Download data
https://bioconnector.github.io/workshops/data/airway_scaledcounts.csv  
https://bioconnector.github.io/workshops/data/airway_metadata.csv  
https://bioconnector.github.io/workshops/data/annotables_grch38.csv  

### Installing packages
```{R}
install.packages(“readr”)
install.packages(“tidyverse”)
if (!requireNamespace("BiocManager", quietly = TRUE)) install.packages("BiocManager") 
BiocManager::install("DESeq2")
```
### Access your libraries
```{R}
library(readr)
library(tidyverse)
library(DESeq2)
```

### importing data into R.
```{R}
mycounts <- read_csv("data/airway_scaledcounts.csv") 
metadata <- read_csv("data/airway_metadata.csv")
anno <- read_csv("data/annotables_grch38.csv")
```
### Examine data
```{R}
head(mycounts)
head(metadata)
```
Determine the class of the object
```{R}
class(mycounts)
```

### Prepare data for DESeq
```{R}
mycounts <- as.data.frame(mycounts)
metadata <- as.data.frame(metadata)
```
Check that the column names of our count data (except the first, which is ensgene) are the same as the IDs from our colData
```{R}
names(mycounts)[-1]
metadata$id
names(mycounts)[-1]==metadata$id
all(names(mycounts)[-1]==metadata$id)
```
### Create DESeq Object
```{R}
dds.data <- DESeqDataSetFromMatrix(countData=mycounts, 
                              colData=metadata, 
                              design=~dex, 
                              tidy=TRUE)
dds
```

### Run DESeq
```{R}
dds <- DESeq(dds.data)
```

### Gather the results
```{R}
res <- results(dds, tidy=TRUE)
res <- tbl_df(res)
res
```
### Work with the `res` file
```{R}
res2 <- arrange(res, padj)
```
How many significantly different genes?

### Join the annotations with results file
```{R}
res.anno <- res2 %>%
  inner_join(anno, by=c("row"="ensgene"))
```