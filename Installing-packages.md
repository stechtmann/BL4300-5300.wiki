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
conda create -n Applied_Genomics -c bioconda -c conda-forge fastqc \
             trimmomatic spades quast \
             bowtie2 java-jdk samtools --yes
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