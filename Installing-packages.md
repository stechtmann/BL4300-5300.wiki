# Install minconda to easily install packages and dependencies
## Obtain and install Miniconda
```{BASH}
cd ~
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```
- During the install, you will be asked to read the End User Agreement and accept the license
- You will also be asked if you want to initialize miniconda - say yes

- After installation is successful run the following command
```{BASH}
source ~/.bashrc
```

## Allow minconda to access to bioconda repository
```{BASH}
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
```

# Install packages for genomics
```{BASH}
conda create -n Applied_Genomics -c bioconda -c conda-forge entrez-direct fastqc fastp megahit quast bowtie2 java-jdk samtools metabat2 bcftools checkm-genome gtdbtk muscle hmmer --yes
```
- During installation you will be asked if you want to proceed - you can say `y`  

# Install Prokka
```{BASH}
conda install -n -n Applied_Genomics -c bioconda -c conda-forge prokka
```
