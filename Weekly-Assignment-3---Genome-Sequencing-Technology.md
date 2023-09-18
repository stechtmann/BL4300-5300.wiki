# Quality Filtering.

1. Download the data using gdown
```{BASH}
gdown -O Ice_Feb_R1.fastq.gz --fuzzy https://drive.google.com/file/d/1MuUpaN35uY7y-WN0Sm-qN6tYb0Ml2y67/edit
gdown -O Ice_Feb_R2.fastq.gz --fuzzy https://drive.google.com/file/d/135NXKptOikjG_I7DUBgfZr2KOoUP6pW-/edit
```
2. Use fastp to quality filter these genomes
3. Assess the quality of the genomic reads.

Answer the following questions.

1. Describe the process of sliding window trimming.
2. Were any adapters detected?
3. How many reads passed filtering?
4. How many reads failed due to low quality?
5. How many reads failed due to being too short?
6. Assess overall trends in the quality of the reads based on the output .html.