# Install minconda to easily install packages and dependencies
## Obtain and install Minconda
```{BASH}
cd ~
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```

## Allow minconda to access to bioconda repository
```{BASH}
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
```

# Install bowtie2 for mapping reads to reference
```{BASH}
conda install bowtie2
```
# Install hisat2 for mapping reads to reference
```{BASH}
conda install -c bioconda hisat2
```
