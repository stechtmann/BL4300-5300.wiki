# Class notes
-  Intoduction to R and R studio
-  Data types and structures in R
-  Packages and respositories.
-  Getting started with R.

# In class activities

## Set up a project
- Open a new R script

## Set your working directory.

## Basic calculations
- Add 3 + 5
- Multiply 200 times 4000

## Variables
- create a variable `y` which is 1000
- create a variable `x` which is 5000
- Multiply your two variables together

## Vectors
### Create a numerical vector
```{R}
glengths <- c(4.6, 3000, 50000) 
glengths
```

### Create a character vector
```{R}
species <- c("ecoli", "human", "corn") 
species
```
## Dataframes
### Create a dataframe
```{R}
df <- data.frame(species, glengths)
```
## Lists
### Create a list of the species vector, the dataframe, and the variable y
```{R}
list<- list(species, df, y)
list
```

## Install packages

### Install tidyverse
```{R}
install.packages(“tidyverse")
```

### Install Dada2
```{R}
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("dada2", version = "3.11")
```

## Download data that we will work with in class.

### Download the count table

The count table an be downloaded from [here](https://raw.githubusercontent.com/stechtmann/BL4300-5300/master/data/In_class/Sediment_Microbial_Community.csv) 

**Download your file to your Desktop**  

## Set your working directory.

1. Click on "Session" in the Rstudio toolbar.  
1. Click on "Set Working Directory".  
1. Click "Choose Directory" in the menu. 
1. Select the desktop of the working directory.

It would be worthwhile to copy the command that ran in the console into your R script for future work.  

## Read in your count table and metadata file into R

### Load the needed packages

```{R}
library(tidyverse)
library(dada2)
```
### Read in data

```{R}
counts<-read.csv("Sediment_Microbial_Community.csv")
```

# Data wrangling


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