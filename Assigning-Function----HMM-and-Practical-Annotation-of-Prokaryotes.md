# Pre-class reading
[Pfam Overview - All sections up to summary](https://www.ebi.ac.uk/training/online/course/pfam-database-creating-protein-families/pfam-entry-types)
# Pre-class installation
-  create an environment for annotation.
```{BASH}
conda create -n annotation prokka augustus
```

# Class Notes
- Bayesian Statistics
- Hidden Markov Models in genomics
     - Hidden Markov Models for gene prediction
     - Hidden Markov Models for protein family identification
- Pfam database
- Annotation of a prokaryotic genome with Prokka
      - Gene calling with Prodigal
      - BLAST against databases of increasing size
      - HMMs to bin remaining ORFs

# In class activity
### Part 1 construct a hidden markov model
**NOTE 1** This activity will be done using a web-based tool ([hmmsearch](https://www.ebi.ac.uk/Tools/hmmer/search/hmmsearch)).  Download data to your computer.
**NOTE 2** Notepad++ is the preferred text editor for opening .fasta and .aln files.  Use AppsAnywhere to use notepad++

#### Background on HMMs and Multiple Sequence Alignments.
Hidden Markov Models (HMMs) must start with a multiple sequence alignment (MSA).  An MSA is similar to a pairwise alignment, however it attempts to align multiple sequences to find conserved regions across as set of sequences.  In the case of the use HMMs for protein family identification an MSA is the first step.  The HMM will use this MSA to learn the important sequence regions that can be used for placing a protein into a particular family.

#### Download an MSA to build an HMM
The data is contained within the code section of this page, under data/in_class/ and is called `CooS.aln`

Here is the link to the [data](https://github.com/stechtmann/BL4300-5300/raw/master/data/In_class/CooS.aln)

#### Build an HMM and search a database using that HMM.
-  Navigate to the [hmmsearch page](https://www.ebi.ac.uk/Tools/hmmer/search/hmmsearch)
-  Either upload `CooS.aln` as a file or open `CooS.aln` using Notepad++ and copy the contents into the text box.
-  Set the database to Reference Proteome
-  Leave other options as default.
-  Press submit.

- This constructs and HMM and searches the reference proteome database for members of this gene family.  You can download the hits as well as the HMM for further searching.
- Command line versions of this program exist ([hmmer](http://hmmer.org/))

### Part 2 Annotate a prokaryotic genome with prokka

Now that we understand the basis for gene calling and functional assignments let's use the prokka pipeline for annotating the T1 SPAdes assembly

#### Copy the T1 SPAdes assembly
```{BASH}
conda activate annotation
cd /scratch_30_day_tmp/username/in_class_assignments
mkdir prokka_annotation
cp de_novo/T1_spades_output/contigs.fasta prokka_annotation
cd prokka_annotation
```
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

#### Run the prokka pipeline on the `contigs_names.fasta` file.
```{BASH}
prokka --outdir T1 --prefix T1 contigs_names.fasta
```
