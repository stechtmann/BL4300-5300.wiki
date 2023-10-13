# Pre-class reading
[Pfam Overview - All sections up to summary](https://www.ebi.ac.uk/training/online/course/pfam-database-creating-protein-families/pfam-entry-types)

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

### Part 1: Identify elements using prodigal.

We are going to use a program called prodigal to annotate the coding sequences in one of our high quality metagenomic bins. Prodigal will identify qualities of the genome that are useful for then training a model to identify genes in this specific organism.

#### Navigate to the bins directory
```{BASH}
cd scratch/InClass/Metagenome/MAGs/bins/
```

#### Make a new directory for your annotations
```{BASH}
mkdir annotation
````

We will now run the prodigal command on bin 3. This bin was a high quality bin that was annotated as a being an Actinomycete.

```{BASH}
mamba activate Applied_Genomics
prodigal -a annotation/bin3.faa -d annotation/bin3.fna -i bin_new.3.fa -o annotation/bin3.genes -p single
```

Here are some details on the command

`prodigal` - name of the program
`-a annotation/bin3.faa` - Save the amino acid sequences for the CDS that are identified in the genome.  
`-d annotation/bin3.fna` - Save the nucleotide sequences for the CDS that are identified in the genome.  
`-i bin_new.3.fa` - The input set of contigs in nucleotide format.  
`-o annotation/bin3.genes` - The output from prodigal that lists details on the basis for the gene calling.  
`-p single` - the method that should be used. Single specifies that it's a single organism (not a metagenome), in which case it will train a  model based on the specific qualities of this sequence. the flag `-p meta` will use a generic model for gene calling since it's can't specifically train a model on the mixed community of a metagenome.  

### Part 2 Annotate a prokaryotic genome with prokka

Now that we understand the basis for gene calling and functional assignments let's use the prokka pipeline for annotating the T1 SPAdes assembly

#### Set things up
Navigate to where your metagenome assembly is
```{BASH}
mamba activate Applied_Genomics
cd scratch/InClass/Metagenome/MAGs/bins/
```
You should see the input files as bin3

#### Run the prokka pipeline on the `final.contigs.fa` file.
```{BASH}
prokka --outdir prokka_bin3 --prefix bin3 bin_new.3.fa
```

### Part 2 construct a hidden markov model

#### Background on HMMs and Multiple Sequence Alignments.
Hidden Markov Models (HMMs) must start with a multiple sequence alignment (MSA).  An MSA is similar to a pairwise alignment, however it attempts to align multiple sequences to find conserved regions across as set of sequences.  In the case of the use HMMs for protein family identification an MSA is the first step.  The HMM will use this MSA to learn the important sequence regions that can be used for placing a protein into a particular family.  This class we're going to build an HMM to search for PETase genes.  PETases are proteins involved in the depolymerization of PET (plastic #1).  We're also going to build one for alkB (an important gene in oil biodegradation).

#### Set things up

```{BASH}
mkdir HMMs
cd HMMs
```

#### Download an the sequence file for PETase
We're going to use a set of sequences from [Write et al 2021](https://microbiomejournal.biomedcentral.com/articles/10.1186/s40168-021-01054-5)

```{BASH}
wget https://raw.githubusercontent.com/R-Wright-1/PET-Plastisphere/master/5_RW_thesis/Degradation_Isolates_HMMer/Alignment.fasta
```
#### Download the sequence file for alkB

```{BASH}
wget https://raw.githubusercontent.com/stechtmann/BL2700/master/data/alkB.txt
```

#### Construct a multiple sequence alignment

```{BASH}
muscle -in Alignment.fasta -out PETase.aln
muscle -in alkB.fasta -out alkB.aln
```
#### Build the HMM
```{BASH}
hmmbuild PETase.hmm PETase.aln
hmmbuild alkB.hmm alkB.aln
```

#### Use the HMM to search the proteins files from your prokaa annotation

Copy the annotation file in to the HMMs directory.
```{BASH}
cp ../prokka_annotation/bin3.faa .
```
Search the amino acid fasta file

```{BASH}
hmmsearch PETase.hmm M1.faa > PETase.out
hmmsearch alkB.hmm M1.faa > alkB.out
```

**Are there any PETase homologs or alkB homologs in your database?**
