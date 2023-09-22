# Pre class reading
[A General bioinformatics background of sequence assembly](https://doi.org/10.1371/journal.pone.0169662.s001) from [Comparing and Evaluating Metagenome Assembly Tools from a Microbiologist’s Perspective - Not Only Size Matters!](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0169662).

**You only have to the read the general bioinformatics background**

# Class notes  
- The challenge of *De novo* assembly  
- Overlap Layout Consensus  
- De bruijn graphs  

# In-class Assignment

### Add Megahit to your conda environment.

### Make a directory for de novo assembly of T1 in the in_class_assignments directory
Navigate to the directory with the cleaned reads

```{BASH}
cd scratch/InClass/Metagenome
```
### Perform Megahit alignment

#### Activate a screen
```{BASH}
screen -S denovo
```
This will open a new screen for your to run the assembly command. We can name this screen (socket) using the `-S` option

To detach from the screen you can type `ctrl-a` followed by `d`. To reattach to the screen you can type `screen -r denovo`

###$ Activate conda environment
```{BASH}
mamba activate Applied_Genomics
```

#### Run the assembly command.
Megahit is a de brujin graph assembler. To see the potential options that could be chosen you can access the help page

```{BASH}
megahit -h
```

The basic megahit command for paired end data looks like the following.

```{BASH}
megahit -1 Forward_R1.fastq.gz -2 Reverse_R2.fastq.gz -r unpaired.fastq.gz -o Output_directory
```
`-1` - The path to the forward (R1) read
`-2` - The path to the reverse (R2) read
`-r` - The path to unpaired reads
`-o` - The name of the output directory

There are other options that can be used in these commands.

By default assemblies will be built with k-mers 21,29,39,59,79,99,119,141. These assemblies will then be merged and compared to result in a final optimized assembly.  You can specify the k-mers to be used by using the `--k-list` option and then specifying the k-mer to be used as a comma separated list.

You can also specify how the graph is simplified. For the sake of this class, we will use the default parameters. 


### Run assembly for the in-class data that we trimmed last week.

```{BASH}
megahit -1 Trimming/Metagenome_R1_trimmed.fastq.gz -2 Trimming/Metagenome_R2_trimmed.fastq.gz -r Trimming/Metagenome_R1_unpaired_trimmed.fastq.gz -o M1_megahit
```

Detatch from the screen
`ctrl-a` then `d`

Reattach to the screen
```{BASH}
screen -r denovo
```
### Assess quality of the assembly.

The next step is to assess the quality of the assembly that was 

```{BASH}
cd de_novo_assembly/
quast M1_megahit/final.contigs.fa -o M1_QUAST_output
```