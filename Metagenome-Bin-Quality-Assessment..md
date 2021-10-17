# Reading

# Class Activity

The bins generated from metabat are fasta files that contain the contigs that were binned together.  One of the first things that we would like to do for each bin is identify the taxonomic composition of the bins.  In order to this we are going to use single copy marker genes.  These are genes that present in almost every organism and present in only one copy.  Therefore we can determine completeness and contamination.  Completeness is a determination of how many of the marker genes are found in each gene.  For example, if there should be 250 of these single copy marker genes in each genome and we find 249, we can assume that the bin is relatively complete.  however if we only find 50, then we can assume the bin is very incomplete.  Similarly, if we find that there are two copies of some of the single copy marker genes we can conclude that the bin is not pure and is contaminated.

We can use the completeness and contamination as a tool for assessing the quality of bin.  [Bowers et al 2017](https://www.nature.com/articles/nbt.3893) proposed a system for classifying the quality of a metagenome assembled genome (MAG).

1. High Quality Bins - Completion > 90% and Contamination < 5%
2. Medium Quality Bins - Completion > 50% and Contamination < 10%
3. Low Quality Bins - Completion <50% and Contamination <10%

We are going to use the program CheckM to perform identification of bins based on 104 single copy marker genes.

We need to first install CheckM

```{BASH}
conda install --name Applied_Genomics -c bioconda checkm-genome
```
This will download checkm and the database to use.  We must tell the program where the database is.

```{BASH}
checkm data setRoot /home/campus14/smtechtm/miniconda3/envs/Applied_Genomics/checkm_data
```

## Check the quality of the bins that you generated.

### Convert file extensions
checkm expects the bin fasta files to have the extension of .fna.  Metabat2 outputs the bins as .fa  We could manually change this or write a for loop.

Navigate to the directory with your bins.
```{BASH}
for file in bins/*.fa
do 
mv $file "${file%.fa}.fna" 
done
```
### Perform CheckM
```{BASH}
checkm lineage_wf bins/ checkm_out/ --reduced_tree
```
Command details
`checkm` - Command  
`lineage_wf` - Workflow to perform assessment of MAG bins  
`bin/` - directory where your bins are.  
`checkm_out/` - output directory to make for output files.  
`--reduced_tree` - This is a faster way of performing assignment on a smaller database.  
 

