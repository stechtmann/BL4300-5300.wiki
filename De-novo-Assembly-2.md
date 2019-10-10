# Pre class reading
[A Comprehensive Study of De Novo Genome Assemblers: Current Challenges and Future Prospective](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5826002/pdf/10.1177_1176934318758650.pdf)
# Class Notes
- Terminology
- How to assess quality of *de novo* assembly
- Number of contigs
  - Genome size
  - N50
  - L50

# In class assignment

### Perform SPAdes denovo assembly on T1 data
```{BASH}
conda activate de_novo
spades.py -k 21,51,71,91,111,127 --careful --pe1-1 T1_R1.cutadapt.fastq --pe1-2 T1_R2.cutadapt.fastq -o T1_spades_output
```
### Check Quality of the Assembly Using QUAST
```{BASH}
cd T1_spades_output
quast contigs.fasta -o Quast_contigs
```
Use WinSCP to open the .html file to examine the quality.