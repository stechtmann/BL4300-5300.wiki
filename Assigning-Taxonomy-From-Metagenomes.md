## How to assign taxonomy

In this activity we will be using very large databases. Since we don't want to download these databases on colossus. So we are going to use the research server in my research lab.

Follow the login instructions discussed in class

## Get the data

We will use the data that is in the data directory.

```{BASH}
cd data/
```
We're working with the cleaned data from the other InClass assignments 

Make a directory for you to perform your work. This directory should be named after your mtu username

```{BASH}
mkdir smtechtm
cd smtechtm
```

Activate the Applied_Genomics environment
```{BASH}
mamba activate Applied_Genomics
```

## Marker genes

### Perform PhyloFlash
[PhyloFlash](http://hrgv.github.io/phyloFlash/) extracts 16S rRNA genes from metagenomes. The 16S rRNA gene is used a phylogenetic marker for identification of taxonomic grouping. This program performs that following.

[PhyloFlash Paper](https://journals.asm.org/doi/10.1128/msystems.00920-20)

1. Aligns each of the reads using bowtie2 to database of 16S rRNA genes. If the reads align to the 16S rRNA then it separates out the read.  1. 16S rRNA reads are assembled using a de novo assembler to generate full-length 16S rRNA reads.  
1. The assembled 16S rRNA reads are aligned and a phylogenetic tree is constructed.  
1. Taxonomy is then assigned to the full-length 16S rRNA reads.  

```{BASH}
phyloFlash.pl -lib TEST -dbhome /data/home/sharedDatabases/phyloflash/138.1 -read1 ../Metagenome_R1_trimmed.fastq.gz -read2 ../Metagenome_R2_trimmed.fastq.gz -almosteverything
```
`phyloFlash.pl` - Name of the program.  
`-lib TEST` - The name for the library.  
`-dbhome /data/home/sharedDatabases/phyloflash/138.1` - Location of the database.  
`-read1 ../../Metagenome_R1_trimmed.fastq.gz` - Location for read 1.  
`-read2 ../../Metagenome_R2_trimmed.fastq.gz` - Location of read 2. 
` -almosteverything` - Performs that major analyses in phyloflash 

## Interleaved
```{BASH}
phyloFlash.pl -lib TEST -dbhome /data/home/sharedDatabases/phyloflash/138.1 -read1 Interlaved.fastq.gz -interleaved -almosteverything
```


Use WinSCP or equivalent to transfer the .html file to your computer and open up the file to observe the output information.

### Download the files here.
HTML File - https://github.com/stechtmann/BL4300-5300/raw/master/data/In_class/TEST.phyloFlash.html  
Log File - https://github.com/stechtmann/BL4300-5300/raw/master/data/In_class/TEST.phyloFlash.log  
Combined output - https://github.com/stechtmann/BL4300-5300/raw/master/data/In_class/TEST.phyloFlash.tar.gz  

You can determine the taxonomy of the recovered 16S rRNA reads by looking at the stacked bar chart as well as by clicking on Taxonomic affiliation of SSU rRNA reads in library

More information on the information that is presented in the output .html can be found [HERE](http://hrgv.github.io/phyloFlash/output.html)

### Perform MetaPhlan 
[MetaPhlan](https://huttenhower.sph.harvard.edu/metaphlan/) aligns reads to marker genes from multiple whole genomes. 

[Metaphlan paper](https://www.nature.com/articles/s41587-023-01688-w)

Metaphlan is installed in a different environment.

Deactivate the Applied_Genomics environment and activate the MetaP environment

```{BASH}
mamba deactivate
mamba activate MetaP
```
```{BASH}
metaphlan ../Metagenome_R1_trimmed.fastq.gz,../Metagenome_R2_trimmed.fastq.gz --bowtie2out metagenome.bowtie2.bz2 --nproc 2 --input_type fastq --bowtie2db /data/home/sharedDatabases/metaPhlan/ -o profiled_metagenome.txt
```
`metaphlan` - Name of the program
`../Metagenome_R1_trimmed.fastq.gz,../Metagenome_R2_trimmed.fastq.gz` - Location of the reads separated by a comma.  
`--bowtie2out metagenome.bowtie2.bz2` - Bowtie mapping file of reads mapped to the databased of marker genes.    
`--nproc 2` - Number of processors.  
`--input_type fastq` - Fastq data as input.  
`--bowtie2db /data/home/sharedDatabases/metaPhlan/` - Location of bowtie2 formatted reference database.  
`-o profiled_metagenome.txt` - output text file.  

*This process takes about 20 minutes to run*
We're going to download the file that is produced from metaphlan (cooking show style)

```{BASH}
wget https://github.com/stechtmann/BL4300-5300/raw/master/data/In_class/profiled_metagenome.txt
```

#### Look at the metaphlan output

```{BASH}
head profiled_metagenome.txt
```

If we want to extract taxonomic information from the text file, we can use some of the unix filters that we learned earlier.

```{BASH}
grep 's__' profiled_metagenome.txt | grep -v 't__' | cut -f1,3
```
`grep 's__' profiled_metagenome.txt` - Find every line that includes `s__`.  
`grep -v t__` - `-v` means only include lines that do not have the search term `t__`.  
`cut -f1,3` - keep fields 1 and 3.  


## Kraken2

Kraken2 is a program similar to metphlan, but is faster and only uses kmer content

```{BASH}
kraken2 --use-names --threads 4 --db /data/home/sharedDatabases/kraken_db/Plus_all_db/ --report QeS1_kraken_report.txt --gzip-compressed --paired QeS1_clean_R1.fastq.gz QeS1_clean_R2.fastq.gz > QeS1_kraken2_report_fungi
```
This command will use paired end data as input and the all taxa database


```{BASH}
bracken -d /data/home/sharedDatabases/kraken_db/Plus_all_db/ -i QeS1_kraken_report_fungi.txt -l S -o QeS1_kraken2_report_fungi.bracken_species.txt 
```
This command will summarize the kraken output at the species level to change the level that you're summarizing at, change the `-l` command
`-l G` will summarize at genus `-l C` will summarize at class level.