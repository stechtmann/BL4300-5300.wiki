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

Now that we understand the basis for gene calling and functional assignments let's use the prokka pipeline for annotating the bin3 assembly

#### Set things up
Navigate to where your metagenome assembly is
```{BASH}
mamba activate Applied_Genomics
cd scratch/InClass/Metagenome/MAGs/bins/
```
You should see the input files as bin3

#### Run the prokka pipeline on the `bin3` file.
```{BASH}
prokka --outdir prokka_bin3 --prefix bin3 bin_new.3.fa
```

### Part 3 construct a hidden markov model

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
muscle -align Alignment.fasta -output PETase.aln
muscle -align alkB.txt -output alkB.aln
```
#### Build the HMM
```{BASH}
hmmbuild PETase.hmm PETase.aln
hmmbuild alkB.hmm alkB.aln
```

#### Use the HMM to search the proteins files from your prokaa annotation

Copy the annotation file in to the HMMs directory.
```{BASH}
cp ../bin3.faa .
```
Search the amino acid fasta file

```{BASH}
hmmsearch PETase.hmm bin3.faa > PETase.out
hmmsearch alkB.hmm bin3.faa > alkB.out
```

**Are there any PETase homologs or alkB homologs in your database?**

## Parsing Prokka and HMM outputs

There are multiple ways of classifying proteins. Most of what we have discussed so far has been placing unknown elements into specific protein families. However often we are interested in grouping proteins from different families that perform similar functions. There are two main types of classification systems that we will be looking at .

### Clusters of Orthologous genes (COGS)

COGs are meant to group orthologs (homologs from different organisms) into groups with similar functions. These COGs are represented by a number that fits into a broad functional grouping. Prokka will assign genes to COGs if it can to be able to provide some additional functional information.
#### COG categories
CELLULAR PROCESSES AND SIGNALING
[D] Cell cycle control, cell division, chromosome partitioning
[M] Cell wall/membrane/envelope biogenesis
[N] Cell motility
[O] Post-translational modification, protein turnover, and chaperones
[T] Signal transduction mechanisms
[U] Intracellular trafficking, secretion, and vesicular transport
[V] Defense mechanisms
[W] Extracellular structures
[Y] Nuclear structure
[Z] Cytoskeleton

INFORMATION STORAGE AND PROCESSING
[A] RNA processing and modification
[B] Chromatin structure and dynamics
[J] Translation, ribosomal structure and biogenesis
[K] Transcription
[L] Replication, recombination and repair

METABOLISM
[C] Energy production and conversion
[E] Amino acid transport and metabolism
[F] Nucleotide transport and metabolism
[G] Carbohydrate transport and metabolism
[H] Coenzyme transport and metabolism
[I] Lipid transport and metabolism
[P] Inorganic ion transport and metabolism
[Q] Secondary metabolites biosynthesis, transport, and catabolism

POORLY CHARACTERIZED
[R] General function prediction only
[S] Function unknown

### Enzyme Commission Numbers

Enzyme Commission Numbers (E.C. numbers) are a functional taxonomy of enzymes that similar to phylogenetic taxonomy has different levels of classification. The E.C. number database can be browsed [here](https://www.enzyme-database.org/class.php)

[1. -. -.-](https://enzyme.expasy.org/EC/1.-.-.-)  Oxidoreductases.
[2. -. -.-](https://enzyme.expasy.org/EC/2.-.-.-)  Transferases.
[3. -. -.-](https://enzyme.expasy.org/EC/3.-.-.-)  Hydrolases.
[4. -. -.-](https://enzyme.expasy.org/EC/4.-.-.-)  Lyases.
[5. -. -.-](https://enzyme.expasy.org/EC/5.-.-.-)  Isomerases.
[6. -. -.-](https://enzyme.expasy.org/EC/6.-.-.-)  Ligases.
[7. -. -.-](https://enzyme.expasy.org/EC/7.-.-.-)  Translocases.

### KEGG Orthologs. 

KEGG: Kyoto Encyclopedia of Genes and Genomes is a database of functional annotations based on metabolic pathways

* Similarly to E.C. numbers and COGs, KEGG uses KEGG Orthology (KO) numbers.
* Each step in a metabolic pathway is given a KO number.
* By annotating the proteins in your genome to KO numbers, it’s possible to identify complete and incomplete pathways.

## Extracting information from the prokka output.

Prokka outputs several files
## Output Files

| Extension | Description |
| --------- | ----------- |
| .gff | This is the master annotation in GFF3 format, containing both sequences and annotations. It can be viewed directly in Artemis or IGV. |
| .gbk | This is a standard Genbank file derived from the master .gff. If the input to prokka was a multi-FASTA, then this will be a multi-Genbank, with one record for each sequence. |
| .fna | Nucleotide FASTA file of the input contig sequences. |
| .faa | Protein FASTA file of the translated CDS sequences. |
| .ffn | Nucleotide FASTA file of all the prediction transcripts (CDS, rRNA, tRNA, tmRNA, misc_RNA) |
| .sqn | An ASN1 format "Sequin" file for submission to Genbank. It needs to be edited to set the correct taxonomy, authors, related publication etc. |
| .fsa | Nucleotide FASTA file of the input contig sequences, used by "tbl2asn" to create the .sqn file. It is mostly the same as the .fna file, but with extra Sequin tags in the sequence description lines. |
| .tbl | Feature Table file, used by "tbl2asn" to create the .sqn file. |
| .err | Unacceptable annotations - the NCBI discrepancy report. |
| .log | Contains all the output that Prokka produced during its run. This is a record of what settings you used, even if the --quiet option was enabled. |
| .txt | Statistics relating to the annotated features found. |
| .tsv | Tab-separated file of all features: locus_tag,ftype,len_bp,gene,EC_number,COG,product |

## Annotation with KEGG

* Use WinSCP to transfer the `bin3.faa` to your computer
* Navigate to GhostKoala on the KEGG website [here](https://www.kegg.jp/ghostkoala/)
* upload the `bin3.faa` to GhostKoala to annotate the bin.  

## Parsing the files

The `.tsv` file contains information for all features: locus_tag,ftype,len_bp,gene,EC_number,COG,product.  This can be used to identify which products have been classified as certain products as well as how many genes have been annotated as a specific protein

### move to the directory with the files
```{BASH}
cd scratch/InClass/Metagenome/MAGs/bins/prokka_bin3
```

### Search for specific genes by name
```{BASH}
grep "Alkane 1-monooxygenase" bin3.tsv
```

### Identify genes that were assigned COGs

Since the tsv file has COGs as column 6, we can use a pipes with cut command to identify genes with COG categories.
#### count the number of genes assigned to COGs
```{BASH}
grep -c "COG" bin3.tsv 
```
#### extract the numbers of each COGs
```{BASH}
cut -d$'\t' -f 6 bin3.tsv | sort | uniq -c |sort -n
```
- The cut command will cut the file based on the tab delimiter `-d$'\t' and extract field 6 '-f 6'.  
- this output gets piped to the sort command which will sort the file to group COG numbers together
- This output will be piped to the uniq -c command, which will count how many replicates there are in this file.
- this output will be piped to the sort command again to sort based on the number (-n).

### the genes with E.C. numbers

#### Count the number of genes with E.C. numbers
```{BASH}
cut -d$'\t' -f 5 bin3.tsv | grep -c "."
```
This will cut the column with E.C. numbers and then count the number of lines with periods since E.C. numbers all have period in the line.

Determine which E.C. number has the most duplicates
```{BASH}
cut -d$'\t' -f 6 bin3.tsv | sort | uniq -c |sort -n
```


