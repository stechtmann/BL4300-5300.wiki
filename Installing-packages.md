# Install minconda to easily install packages and dependencies
## Obtain and install Miniconda
```{BASH}
cd ~
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-$(uname)-$(uname -m).sh"
bash Mambaforge-$(uname)-$(uname -m).sh
```
- During the install, you will be asked to read the End User Agreement and accept the license
- You will also be asked if you want to initialize miniconda - say yes

- After installation is successful run the following command
```{BASH}
source ~/.bashrc
```

# Install packages for genomics
```{BASH}
mamba create -n Applied_Genomics -c bioconda -c conda-forge gdown entrez-direct fastqc fastp hifiasm_meta megahit quast bowtie2 samtools metabat2 bcftools checkm-genome gtdbtk muscle hmmer prokka
```
- During installation you will be asked if you want to proceed - you can say `y`  

# Configure Installation

## Check to make sure the environment was created

```{BASH}
mamba activate Applied_Genomics
```

## Finish set up for CheckM

At the end of the mamba install there will be a command that looks like the following

```{BASH}
checkm data setRoot /home/campus14/smtechtm/mambaforge/envs/Applied_Genomics/checkm_data
```

You will need to copy that and run that command. It will need to be updated from what you see above. This command is for my PATH, but will be different for yours. You will need to adjust the `campus14/` and the `smtechtm/` portion to be correct for you.

