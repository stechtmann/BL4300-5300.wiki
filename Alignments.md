# Pre class reading
[The origin of eukaryotic organelles - Schwartz and Dayhoff](https://www.jstor.org/stable/pdf/1745787.pdf?refreqid=excelsior%3Aa1b76fddcaab7c05d054793e94136c5b)

# Class notes
- Finish up trimming
- Discussion of homology  
  - Margret Dayhoff
  - Protein evolution
- Scoring an alignment
- Pairwise alignments  
  - Global Alignments (Needleman-Wunsch)  
  - Local alignments (Smith-Waterman)

# In class activity
## Part 1 - move your `in_class_assignments` directory to the scratch space
```{BASH}
cp -a ~/in_class_assignments/ /scratch_30_day_tmp/username/
```
## Part 2 - Quality Trimming
- navigate to the new `trimming` directory in the `in_class_assignments` directory that is now in the 30 day tmp directory
- Perform quality trimming with cutadapt
```BASH
cutadapt -q 20,20 -a CTGTCTCTTATACACATCTCCGAGCCCACGAGAC -A CTGTCTCTTATACACATCTGACGCTGCCGACGA -m 50 --max-n 0 -o T1_R1.cutadapt.fastq -p T1_R2.cutadapt.fastq T1_R1.fastq.gz T1_R2.fastq.gz
```
-q = specifies the minimum quality score (here we have use 20)  
-a = adaptor sequences for forward read ([Here](https://support.illumina.com/bulletins/2016/04/adapter-trimming-why-are-adapter-sequences-trimmed-from-only-the--ends-of-reads.html) is where you can find more information about Illumina adaptors. 
-A = adaptor sequence for reverse read  
-m = minimum length  
--max-n = maximum number of N calls allowed  
-o = forward output (because we gave paired inputs we will specify two outputs)  
-p = reverse output  

## Part 3 - Assess quality of the trimmed reads
- Assess the quality of your trimmed reads with fastQC  


# Optional practice with alignments 

*Part 1 - Needleman-Wunsch*
- using the [hemoglobin.fasta](https://github.com/stechtmann/BL4300-5300/blob/master/data/In_class/hemoglobin.fasta) file determine the relatedness of the human hemoglobin to the other hemoglobin homologus
- use the [Needle](https://www.ebi.ac.uk/Tools/psa/emboss_needle/) web application on EBI.
- Perform a pairwise alignment for homo sapiens versus all of the others.  
- Record the following for each of the pairwise alignments
  - score   
  - percent  
  - identity

*Part 2 - Smith-Waterman*
- Use the same two sequences in the [Water](https://www.ebi.ac.uk/Tools/psa/emboss_water/) web application to perform a local alignment
- Perform a pairwise alignment for homo sapiens versus all of the others.  
- Record the following for each of the pairwise alignments
  - score   
  - percent  
  - identity

*Part 3 - Multiple sequence alignment*
- Using the multi-fasta file [CPN.fasta](https://github.com/stechtmann/BL4300-5300/blob/master/data/In_class/CPN.fasta)
- Upload this file into the [MUSCLE](https://www.ebi.ac.uk/Tools/msa/muscle/) web application and perform a multiple sequence alignment.
- Identify blocks of conservation.