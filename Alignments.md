# Pre class reading
[The origin of eukaryotic organelles - Schwartz and Dayhoff](https://www.jstor.org/stable/pdf/1745787.pdf?refreqid=excelsior%3Aa1b76fddcaab7c05d054793e94136c5b)

# Class notes
- Discussion of homology  
  - Margret Dayhoff
  - Protein evolution
- Scoring an alignment
- Pairwise alignments  
  - Global Alignments (Needleman-Wunsch)  
  - Local alignments (Smith-Waterman)
- Multiple sequence alignments  

# In-class Assignment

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