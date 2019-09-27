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
## Create an environment for packages that need python 2
```{BASH}
conda create -name py2 python=2.7
```
# Install fastqc for quality assessment of raw sequencing data
```{BASH}
conda install fastqc
```
# Install cutadapt for quality trimming and filtering
```{BASH}
conda install cutadapt
```

# Install bowtie2 for mapping reads to reference
```{BASH}
conda install bowtie2
```
# Install hisat2 for mapping reads to reference
Hisat2 was created for python 2, so we need to activate the python 2 environment (py2)
```{BASH}
source activate py2
conda install hisat2
```
You can then run hisat2 commands.  

When you're finished deactivate the py2 environment
```{BASH}
conda deactivate
```
