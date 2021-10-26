# Pre-class reading
[Pfam Overview - All sections up to summary](https://www.ebi.ac.uk/training/online/course/pfam-database-creating-protein-families/pfam-entry-types)
# Pre-class installation
-  create an environment for annotation.
```{BASH}
conda install --name Applied_Genomics -c bioconda muscle hmmer prokka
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

### Part 2 Annotate a prokaryotic genome with prokka

Now that we understand the basis for gene calling and functional assignments let's use the prokka pipeline for annotating the T1 SPAdes assembly

#### Set things up
Navigate to where your metagenome assembly is
```{BASH}
conda activate Applied_Genomics
cd /scratch_30_day_tmp/username/de_novo_assembly
```
Check to make sure it's the right folder by looking at the log file
```{BASH}
head log
```
You should see the input files as M1

#### Run the prokka pipeline on the `final.contigs.fa` file.
```{BASH}
prokka --outdir prokka_M1 --prefix M1 final.contigs.fa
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
cp ../prokka_annotation/M1.faa .
```
Search the amino acid fasta file

```{BASH}
hmmsearch PETase.hmm M1.faa > PETase.out
hmmsearch alkB.hmm M1.faa > alkB.out
```

**Are there any PETase homologs or alkB homologs in your database?**
