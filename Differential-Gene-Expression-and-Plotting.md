# Useful resources
[R for Data Science](https://r4ds.had.co.nz/)
[R Graphics Cookbook](http://www.cookbook-r.com/Graphs/)

# Class Notes
- Differential Gene
- Stats for differential gene expression
- Tidy verse

# In class activity
## Download data that we will work with in class.

### Download the count table

The count table an be downloaded from [here](https://raw.githubusercontent.com/stechtmann/BL4300-5300/master/data/In_class/GSE80323_normalized_gene_tpm.csv) 

### Download the metadata file.

The metadata file can be downloaded from [here](https://raw.githubusercontent.com/stechtmann/BL4300-5300/master/data/In_class/RNASeq_metadata.csv).

### Download the annotation file.

The annotation file is not necessary but helps to provide some information about what the gene symbols mean.

You can download the annotation file [here](https://raw.githubusercontent.com/stechtmann/BL4300-5300/master/data/In_class/Drosophila_geneID_name.csv)

**Place the count table and the metadata table in to a folder in your working directory**

## Read in your count table and metadata file into R

### Load the needed packages

```{R}
library(tidyverse)
library(DESeq2)
```
### Read in data

```{R}
counts<-read.csv("GSE80323_normalized_gene_tpm.csv")
metadata<-read.csv("RNASeq_metadata.csv")
annotation<-read.csv("Drosophila_geneID_name.csv")
```

# Differential Gene Expression


## Prepare the data
Combine the counts and metadata file into a DESeq2 object for differential gene expression analysis
```{R}
dds.data <- DESeqDataSetFromMatrix(countData=counts, 
                                   colData=metadata, 
                                   design=~dex, 
                                   tidy=TRUE)
```
Here is the logic of this command.
1. Create an object called `dds.data`
2. Use the `DESeqDataSetFromMatrix` command
3. Specify the count data `countData=counts`
4. Specify the metadata `colData=metadata`
5. Specify the statistical design `design=~dex` the `~` is the statistical comparison
6. Specify the format of the data `tidy=TRUE`

## Perform DESeq

```{R}
dds <- DESeq(dds.data)
```

## Extract the results

```{R}
res <- results(dds, contrast=c("dex","Normal","Three_times"))
```

## Look at the results file

```{R}
res
```
The output should say Three-times vs. Normal.  This helps to determine if the gene was up or down regulated in the treatment. Log2FoldChange indicates how differentially expressed the gene is between the two conditions. 

It is calculated by subtracting the expression in the second group (Normal) from the first group (Three-times). and taking the log2 of that difference So the following is true.  
1.  Genes with a positive log2FoldChange are higher in the Three-times treatment than the Control (Normal) and are thus up-regulated in elevated gravity.
2. Genes with negative log2FoldChange are higher in the Control than the treatment (Three-times) and are thus down regulated in the higher gravity (or up-regulated in normal gravity).

## Convert the results list to a dataframe.

```{R}
res.df<-as.data.frame(res)
```

# Tidyverse: working with the `res` file

## Extract only the columns that include (baseMean, log2FoldChange, padj)

```{R}
res.df2<-res.df%>%
  select(baseMean, log2FoldChange, padj)
```

## Remove rows that have an `NA` in them

```{R}
res.df2<-na.omit(res.df2) 
```

## Extract only the rows that are significant based on adjusted p-value
```{R}
sigtab<-res.df2%>%
  filter(padj<=0.05)
```
filter is a command to select rows based on some logical statement.  
Here the logical statement is if the value in the column `padj` is less than (`<`) or equal to (`=`) 0.05  

**How many genes are significantly differentially expressed?**  

**Should we include log fold change as well?**

## Extracting rows that siginficant based on adjusted p-value and have a log fold change of less than -2 or greater than 2

```{R}
sigtab<-res.df2%>%
  filter(padj<=0.05 & log2FoldChange>=2 | log2FoldChange<=-2)
```
Here the logical statement is if the value in the column `padj` is less than (`<`) or equal to (`=`) 0.05 and (`&`) the log2FoldChange is greater than or equal to (`>=`) 2 or (`|`) the log2FoldChange is less than or equal to (`<=`) -2.  

Since the sign of the log2FoldChange column is important for determining which condition the gene was enriched in it's important to take both the positive and negative values.


## Add other columns

Make a label column in the original dataframe (`res.df`) that indicates if a gene is enriched in the normal gravity, the three-times gravity or is not significantly enriched.
```{R}
res.df.labeled<-res.df2%>%
  mutate(significance=ifelse(padj<=0.05 & log2FoldChange>=2, "Three-times", 
                             ifelse(padj<=0.05 & log2FoldChange<=-2, "Normal",
                                    "Non-significant")))
```
The logic behind this command is as follows:  
1. create a new dataframe called `res.df.labeled`
2. fill that dataframe (`<-`)
3. open `res.df2` and pipe (`%>%`) that to the following.
4. `mutate` add a new column called `significance`
5. Fill significance with the following
     - if (`ifelse) `padj` is less than or equal to 0.05 *and* log2FoldChange is greater than 2 then call it `"Three-times"`
     - Otherwise - if (`ifelse) `padj` is less than or equal to 0.05 *and* log2FoldChange is less than -2 then call it `"Normal"`
     - Otherise call everything else `"Non-significant"`

## Use `group_by` and `summarize` to determine the median adjusted p-values for the different groups.

```{R}
res.df.labeled%>%
  group_by(significance)%>%
  summarize(median(padj))
````