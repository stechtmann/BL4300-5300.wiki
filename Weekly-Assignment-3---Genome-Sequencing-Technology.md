# Quality Filtering.

1. Download the data using gdown
```{BASH}
gdown -O HW1_R1.fastq --fuzzy https://drive.google.com/file/d/10wEy8qLmdXDXyu8_sMPBkqwboixncSl_/edit
gdown -O HW1_R2.fastq --fuzzy https://drive.google.com/file/d/1Mr1Vyc2ICvjt3H76ZvZuvqban-tMX7Y3/edit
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