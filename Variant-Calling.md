# Pre class reading
[A beginners guide to SNP calling from high-throughput DNA-sequencing data](http://folk.uio.no/jonkl/StuffForMBV-INFx410/Articles/AAltmann.pdf)
# Class notes
- Types of variation (SNP, INDEL, structural variants) 
- How to identify SNPs?
- What is variant calling?  
- types of files `.sam`, `.bam`, `.bai`, `.vcf`

# In-class exercise
### Prepare data for variant calling
- convert to a sorted `.bam` file
```{BASH}
samtools view -b 6008.sam | samtools sort - > 6008.bam
```
-  Index the sorted `.bam` file
```{BASH}
samtools index 6008.bam 
```
### Variant calling
- make a new directory for variants
```{BASH}
mkdir variant
cd variant
```
- Copy the reference genome to the `variant` directory
```{BASH}
cp ../C.hydrogenoformans_Z2901.fasta .
```
- index the reference for variant calling
```{BASH}
samtools faidx C.hydrogenoformans_Z2901.fasta
```
- Copy the indexed .bam file to the variant calling dir
```{BASH}
cp ../6008.bam .
```
### Perform variant calling on the `.bam` file
```{BASH}
bcftools mpileup -f C.hydrogenoformans_Z2901.fasta 6008.bam | bcftools call -mv -Ob --ploidy 1 -o raw.calls.bcf
```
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
### Make a consensus fasta assembly for 
#### Zip the `.vcf` file
```{BASH}
bgzip calls.vcf
```
#### Index the zipped `.vcf.gz` file
```{BASH}
bcftools index calls.vcf.gz
```
#### Make consensus fasta
```{BASH}
cat C.hydrogenoformans_Z2901.fasta | bcftools consensus calls.vcf.gz > C.hydrogenoformans_DSMZ.fasta
```
### Visualize
1. Visualize the alignments and the SNP calls in the genome browser `igv`.  

[Example to follow](https://wurmlab.github.io/genomicscourse/2016-SIB/practicals/population_genetics/map_call)