# Pre Class Reading
None 

# Class Notes
-  Review of the annotation process  
    - Gene calling
    - Element classification
-  Run prokaryotic annotation with prokka  
-  Output types  
-  Binning genes into larger categories  
    - COGs  
    - EC Numbers  
    - GO  
- Annotating Eukaryotic genomes
    - Using additional information to inform gene calling

# In class activity

## Helpful way of getting to scratch
You an create "shortcuts" to particular directories using a symbolic link

```{BASH}
ln -s /scratch_30_day_tmp/smtechtm/ scratch
```

## Prokaryotic annotation

### Set up

```{BASH}
conda activate annotation
cd ~/scratch/in_class_assignments
mkdir prokka_annotation
```

### Copy the SPAdes assembled T1 genome from the *de novo* assembly activity
```{BASH}
cp de_novo/T1_spades_output/contigs.fasta prokka_annotation
cd prokka_annotation
```

### Use prokka to annotate the T1 assembled genome
#### Format the SPAdes assembly to be compatible with prokka
Prokka does not like long names as is the natural output of SPAdes.  To prepare our data for processing with prokka, we must change the names of the contigs.  We will use a unix filter known as `awk` to perform this change.
```{BASH}
awk '/^>/{print ">T1_" ++i; next}{print}' < contigs.fasta > contigs_names.fasta
```
This command is performing the following function.
-  search for lines that start with `>`
-  replace the `>` with `>T1_`
-  after the `T1_` add a number with the first instance being 1 and each instance increasing by 1
-  read in `contigs.fasta`
-  output a new file `contigs_names.fasta

#### Run prokka
```{BASH}
prokka --outdir T1 --prefix T1 contigs_names.fasta
```
## Eukaryotic annotation

### Obtain the portion of the chromosome 2 of *Drosophila pseudoobscura* from the class GitHub site
-  Navigate to the home page on the course GitHub page
-  Find the file named `D.ps.short.fasta` in the data/in_class directory
-  Find the the link the raw data
-  Set up a wget command to download this file into your annotation directory

### Use augustus to call genes for this region of the chromosome
```{BASH}
augustus --UTR=on --species=fly D.ps.short.fasta > D.ps.gff
```

