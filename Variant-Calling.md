# Pre class reading
[A beginners guide to SNP calling from high-throughput DNA-sequencing data](http://folk.uio.no/jonkl/StuffForMBV-INFx410/Articles/AAltmann.pdf)
# Class notes
- Types of variation (SNP, INDEL, structural variants) 
- How to identify SNPs?
- What is variant calling?  
- types of files `.sam`, `.bam`, `.bai`, `.vcf`

# In-class exercise

## Count how many reads mapped 

### You need to convert your `.sam` file to binary form `.bam` and then sort it.

```{BASH}
samtools view -b M1_map.sam |samtools sort -  > out.bam
```
Command details
`samtools` - name of the program  
`view` - open the `.sam` file  
`-b` - view the `.sam` file in the form of a `.bam` file.  
`M1_map.sam` - name of the file to open  
`|` - pipe to the following command  
`samtools` - program to use  
`sort`- sort the opened file 
`-` - Sort what was piped from the previous command  
`>` - Send to a new file  
`out.bam` - name of the new file to make  

### Once sorted you need to index the file 

```{BASH}
samtools index out.bam
```
Command Details
'samtools' - Program to use  
'index' - index the input file  
'out.bam' - The sorted `.bam` file  

### Then calculate stats
```{BASH}
samtools idxstats out.bam > coverage.txt
```

`samtools` - use samtools  
`idxstats` - calculate stats  
`out.bam` - use the sorted and indexed `.bam` file  
`>` - send to a new file  
`coverage.txt` - name of new file  

This file will have four columns  
1. The name of the contig  
2. The length of the contig  
3. The number reads mapped to that contig  
4. The number of pairs that only one read mapped to that contig

### Consider coverage
Typically you see that the longer contigs have more reads mapped to them.  Does this mean that the longer contigs have higher coverage?

How might you normalize the reads to determine coverage?

## Variant calling
As part of today's in-class activity we're calling variants for a genome of a closely related species.  The genome of the thermophilic carbon monoxide (CO) oxidizer **Carboxydothermus hydrogenoformans** Z2901 was sequenced after being evolved in the lab for growth in the presence of pyruvate removing the need of **C. hydrogenoformans** to grow on carbon monoxide. The genome of the non-evolved strain was also sequenced.  This strain DSMZ was compared with the evolved strain to identify variants.

## Download the mapped `.sam` file.

1. Download the [reference genome](https://drive.google.com/file/d/17mz5ybdgav58hgtw-UlIv_YtAkZRzGJ1/view?usp=sharing) from google drive 
2. Download the [`sam` file](https://drive.google.com/file/d/1DPt5aCFK7cALZHx6QjykuiXcbRJenr8T/view?usp=sharing)
3. Make a directory for variant calling
4. Then upload both files to to colossus using WinSCP/FileZilla 

### Prepare data for variant calling
- convert to a sorted `.bam` file
```{BASH}
samtools view -b 6008.sam | samtools sort - > 6008.bam
```
-  Index the sorted `.bam` file
```{BASH}
samtools index 6008.bam 
```
- index the reference for variant calling
```{BASH}
samtools faidx C.hydrogenoformans_Z2901.fasta
```
### Variant calling

```{BASH}
bcftools mpileup -f C.hydrogenoformans_Z2901.fasta 6008.bam | bcftools call -mv -Ob --ploidy 1 -o raw.calls.bcf
```
`bcftools mpileup` - Prepare the file for variant calling  
`-f` - specify the reference genome  
`6008.bam` - specify the `.bam` file  
`bcftools call` - call variants  
`-mv -Ob --ploidy 1` - set parameters (call variants assuming a ploidy of 1)  
`-o raw.calls.bcf` - output file  
- Filter the variant calls

```{BASH}
bcftools filter --exclud 'QUAL < 30' raw.calls.bcf > calls.vcf
```
- Examine all of the variant calls
```{BASH}
less calls.vcf
```
- Extract only SNPs
```{BASH}
bcftools view -v snps calls.vcf > snp.vcf
```