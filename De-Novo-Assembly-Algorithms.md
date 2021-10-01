# Pre class reading
[A General bioinformatics background of sequence assembly](https://doi.org/10.1371/journal.pone.0169662.s001) from [Comparing and Evaluating Metagenome Assembly Tools from a Microbiologist’s Perspective - Not Only Size Matters!](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0169662).

**You only have to the read the general bioinformatics background**

# Class notes  
- The challenge of *De novo* assembly  
- Overlap Layout Consensus  
- De bruijn graphs  

# In-class Assignment

### Activate conda environment
```{BASH}
conda activate Applied_Genomics
```

### Make a directory for de novo assembly of T1 in the in_class_assignments directory
Navigate to the directory with the cleaned reads

```{BASH}
cd Metagenome
mkdir de_novo_assembly
```
### Copy T1_filtered reads into this directory
```{BASH}
cp *.fq.gz de_novo_assembly
```

### Perform SPAdes alignment
Activate a screen
```{BASH}
screen
```
```{BASH}
spades.py -k 21,51,71,91,111,127 --careful --pe1-1 M1_paired_R1.fq.gz --pe1-2 M1_paired_R2.fq.gz -s M1_unpaired_R1.fq.gz -s M1_unpaired_R2.fq.gz -o M1_spades_output
```

Detatch from the screen
`ctrl-a` then `d`

Reattach to the screen
```{BASH}
screen -r
```
### Assess quality of the assembly.
```{BASH}
quast M1_spades_output/contigs.fasta -o QUAST_output
```