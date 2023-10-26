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

# Asgard Archaea in Marine Sediments

Asgard archaea a group of archaea that have been found in diverse marine locations. They are of interest because they are believe to be related to the protoeukaryotes. They contain many eukaryote specific genes and phylogenetically branch off of the tree of life between the Archaea and the Eukaryotes. Here we have dataset of samples from marine sediments from the Caspian Sea and Mediterranean Sea. This dataset is metagenomic data from multiple cores (two cores from the Caspian and one core from the Mediterranean). The shotgun metagenomic data was analyzed with phyloFlash to identify and annotate 16S rRNA genes from the metagenomes.

Today we are interested in identifying if there is a higher abundance of asgard archaea in the Mediterranean relative to the Caspian Sea.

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
counts<-read.csv("Sediment_Microbial_Community.txt")
```

# Data wrangling

There are several tools within the tidyverse that can be used for parsing 


