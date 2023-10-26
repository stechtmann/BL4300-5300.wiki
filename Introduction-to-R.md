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

Today we are interested in identifying if there is a higher abundance of different orders of asgard archaea in the Mediterranean relative to the Caspian Sea.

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

#### Select that data to use

The data has more columns than we need to use.  We are only interested in the following information.
1. Sample
1. Abundance
1. basin
1. Phylum
1. Class
1. Order
1. Family
1. Core
1. Depth

All of the other columns we don't need.

We are going to use the `select` funtion to only select the columns that we want.

```{R}
count_clean<-counts%>%
    select(Sample,Abundance,basin,Phylum,Class,Order,Family,Core,Depth)
```

### `filter`

The `filter` function in `dplyr` as part of `tidyverse` is similar to `grep` command, which will extract lines that match a pattern. However, you can specify which column in the dataframe you specifically want to look in.. This will extract the rows that you want to keep.  It does this by keeping the rows that have a specific value in a specified column.

Let's keep all of the rows that were part of the Archaea

```{R}
Archaea<-count_clean%>%
  filter(Phylum=="Archaea")
```
Let's keep all of the rows that were part of the Asgardarchaeota
```{R}
Asgard<-count_clean%>%
  filter(Class=="Asgardarchaeota")
```
We can also use logical statements to keep values that match one thing or another.  The "or" symbol is `|`  The "and" symbol is `&`.

Let's keep all of the rows that are either from the Class Asgardarchaeota, or the Order Methanobacteria, or the Order Methanosarcinia

```{R}
Asgard_Methano<-count_clean%>%
filter(Class=="Asgardarchaeota"|Order=="Methanobacteria"|Order=="Methanosarcinia")
```
### `mutate`

The mutate function will create a new column and populate it with a particular output.

Let's create a column called `Norm_count` that is the log base 10 transformation of the counts found in the Abundance column.

```{R}
Count_log <- count_clean%>%
mutate( Norm_count = (log10(Abundance))
```

### `group_by` and `summarize`

The `group_by` and `summarize` commands allow for summarizing statistics about the different groups in the dataset.

These two commands are often run in series and piped together to create a pipeline.  The pipe symbol (`%>%`) connects two tidy verse functions

Since we are interested in identifying if there is a higher abundance of different orders of asgard archaea in the Mediterranean relative to the Caspian Sea, lets summarize by basin first

```{R}
Asgard%>%
  group_by(basin)%>%
  summarize(mean_abund=mean(Abundance, na.rm = TRUE))
```

We can also add columns to this summary by adding calculations to the summarize command within the parentheses. Let's also calculate the standard deviation for these averages
```{R}
Asgard%>%
  group_by(basin)%>%
  summarize(mean_abund=mean(Abundance, na.rm = TRUE),
            sd_abund=sd(Abundance, na.rm = TRUE))
```
We are beginning to explore our data and potentially able to test some of these hypotheses.

We might also be interested in seeing if there are certain orders within the Asgardarchaeota that are more abundant in the Caspian Sea

Let's calculate the mean abundance of all of the Orders of Asgardarchaeota in the data set by grouping the entries by the `Order` and summarize by calculating the `mean` of the `Abundance` column

```{R}
Asgard%>%
  group_by(Order)%>%
  summarize(mean_abund=mean(Abundance, na.rm = TRUE),
            sd_abund=sd(Abundance, na.rm = TRUE))
```


This is summarizing the data for both basins together, if we want to separate the data by basin as well as order, we add basin to the `group_by` function

```{R}
Asgard%>%
  group_by(Order,basin)%>%
  summarize(mean_abund=mean(Abundance, na.rm = TRUE))
```



You can also summarize multiple columns as the same time

```{R}
Summary<-Buzzard_clean2 %>%
group_by(spcode)%>%
summarize(mean_abund=mean(Abund.n, na.rm = TRUE),
sd_abund=sd(Abund.n, na.rm = TRUE),
mean_biomass=mean(biomass, na.rm = TRUE),
sd_biomass=sd(biomass, na.rm = TRUE),
mean_area=mean(basal.area, na.rm = TRUE),
sd_area=sd(basal.area, na.rm = TRUE))
```


### `arrange`
To make displaying your data simpler, the `arrange` command can be used to order your data.

```{R}
Buzzard_clean2 %>%
group_by(spcode)%>%
summarize(mean_abund=mean(Abund.n, na.rm = TRUE))%>
arrange(mean_abund)
```
This orders the data by lowest to highest (ascending).  To order your data in a descending manner you can use `desc()
```{R}
Buzzard_clean2 %>%
group_by(spcode)%>%
summarize(mean_abund=mean(Abund.n, na.rm = TRUE))%>
arrange(desc(mean_abund))
```

