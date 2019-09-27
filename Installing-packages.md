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

# Install fastqc for quality assessment of raw sequencing data
```{BASH}
conda install fastqc
```
- During installation you will be asked if you want to proceed - you can say `y`  
# Install script for downloading data from google drive
```{BASH}
cd ~
mkdir software
cd software
wget https://raw.githubusercontent.com/circulosmeos/gdown.pl/master/gdown.pl
chmod +x gdown.pl
```
Now you must add this directory to your path so that you can access this script from anywhere. Use nano to edit the .bashrc file
```{BASH}
nano ~/.bashrc
```
Add to the bottom of the file
```{BASH}
export PATH="~/software/:$PATH"
```
- Save the file

- Then run the following command
```{BASH}
source ~/.bashrc
```
-  Next time you log in you will automatically have access to this script
-  You should now have the ability to run gdown.pl from anywhere.
# Install cutadapt for quality trimming and filtering
```{BASH}
conda install cutadapt
```
-  During installation, you will be asked if you want to install new packages. You can reply with `y`.
# Install bowtie2 for mapping reads to reference
```{BASH}
conda install bowtie2
```
-  During installation, you will be asked if you want to install new packages. You can reply with `y`.

# Install hisat2 for mapping reads to reference
Hisat2 was created for python 2, so we need to activate the python 2 so we must create and environment for python 2

## Create an environment for packages that need python 2
```{BASH}
conda create --name py2 python=2.7
```
-  During creation of the enviornment, you will be asked if you want to install new packages. You can reply with `y`.

## Install Hisat2
```{BASH}
conda activate py2
conda install hisat2
```
-  During installation, you will be asked if you want to install new packages. You can reply with `y`.

You can then run hisat2 commands.  

When you're finished deactivate the py2 environment
```{BASH}
conda deactivate
```
