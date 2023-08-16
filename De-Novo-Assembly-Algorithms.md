# Pre class reading
[A General bioinformatics background of sequence assembly](https://doi.org/10.1371/journal.pone.0169662.s001) from [Comparing and Evaluating Metagenome Assembly Tools from a Microbiologist’s Perspective - Not Only Size Matters!](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0169662).

**You only have to the read the general bioinformatics background**

# Class notes  
- The challenge of *De novo* assembly  
- Overlap Layout Consensus  
- De bruijn graphs  

# In-class Assignment

### Add Megahit to your conda environment.

### Activate conda environment
```{BASH}
mamba activate Applied_Genomics
```

### Make a directory for de novo assembly of T1 in the in_class_assignments directory
Navigate to the directory with the cleaned reads

```{BASH}
cd InClass
cd Metagenome
mkdir de_novo_assembly
```
### Perform Megahit alignment
#### Activate a screen
```{BASH}
screen
```
#### Navigate into the
```{BASH}
megahit -1 Trimming/Metagenome_R1_trimmed.fastq.gz -2 Trimming/Metagenome_R2_trimmed.fastq.gz -r Trimming/Metagenome_R1_unpaired_trimmed.fastq.gz -o de_novo_assembly/M1_megahit
```

Detatch from the screen
`ctrl-a` then `d`

Reattach to the screen
```{BASH}
screen -r
```
### Assess quality of the assembly.
```{BASH}
cd de_novo_assembly/
quast M1_megahit/final.contigs.fa -o M1_QUAST_output
```