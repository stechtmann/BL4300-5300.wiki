# Pre class reading
[Genbank file overview](https://www.ncbi.nlm.nih.gov/Sitemap/samplerecord.html)  
**Optional, but an important reference**  
[Sequence file types](https://www.ncbi.nlm.nih.gov/sra/docs/submitformats/#illumina)  

# Class notes  
- Anatomy of key data types from NCBI  
- Running custom scripts.
- For loops and if statements (If there is time)  

# In class assignments
Start by moving into the `in_class_assignment` directory and creating a directory for handing_sequence_data

## Part 1 - Download a genbank file for the genome for the chromosome 4 of *Arabidopsis thaliana* (CP002687.1) using efetch.  

1. To start off we are going to use the commands we learned last class to download the genbank file for chromosome 4 of *Arabidopsis thaliana* (CP002687.1)  
1. To do this we will use efetch.  
```BASH
efetch -db=nucleotide -id=CP002687.1 –format=gb>A.thaliana_ch4.gbk
```
## Part 2 - Use the custom script `genbank_to_fasta.py` to convert the `genbank` file to a `fasta`.  
1. Next we will download a custom script to convert the genbank file into a fasta file of protein sequences.  To do this we will use the wget command which can be used to download files from a url.
```BASH
wget https://rocaplab.ocean.washington.edu/files/genbank_to_fasta_v1.2.zip
```
1. This is a zipped file, so we must first unzip the file.  
```BASH
unzip genbank_to_fasta_v1.2.zip
```
1. This creates a directory with two files in the director
   1. The python script.
   1. A readme with information about the script.

1. Change directory into the `genbank_to_fasta_v1.2` directory.
```BASH
cd genbank_to_fasta_v1.2
```

1. Move the `genbank_to_fasta.py` script to the handeling_sequence_data directory.
```BASH
mv genbank_to_fasta.py ..
```

1. Now we will run the script to convert the `A.thaliana_ch4.gbk` file to a fasta called `A.thaliana_ch4.fasta`
```BASH
python genbank_to_fasta.py -i A.thaliana_ch4.gbk -o A.thaliana_ch4.fasta
```

## Part 3 for loops and bash scripting 

We will now use for loops to process a large number of `.fasta`. files.  The goal of this will be to change the names of a large number of files.

1. Download a tarred object from git site.
Download a tarred object of a directory with ~1000 `.fasta` files.  Again we will use the `wget` command
```BASH
wget https://raw.githubusercontent.com/stechtmann/BL4300-5300/master/data/In_class/lots_o_fastas.tar.gz
```
1. Untar the object
This is a zipped and tarred object, so you must unzip and untar the object.
```BASH
tar xvzf lots_o_fastas.tar.gz
```

1. write a for loop to rename all of the files with the `.fa` extension to `.fasta` and move all of the newly named `.fasta` files into a new directory named `fastas`

I would like to rename all of the files with the `.fasta` files to be more descriptive and have the file extension of `.amino.acid`.  The following for loop can perform this function

```BASH
for files in *.fasta  
do  
     mv -- "$files" "${files/%.fasta/.amino.acid}"  
done
```  
We can modify this code and turn it into a bash script by adding the following
1. Make sure that you are in the `lots_o_fasta` directory
1. Use nano to create a file called `rename.sh`
1. put the following in the `rename.sh` file and save it
```BASH
#!/bin/bash
for files in *$1 
do  
     mv -- "$files" "${files/%$1/$2}"  
done
```  
1. The following things are import to know about this for loop.  
    1. The first line is known as the shebang `#!/bin/bash` and defines the path to the interpreter which will then describe the language in which the program is made.  
    1. The `$1` is a position argument.  This allows us to change what we search for and use in our for loop easily and define what we want to put there by the first text following the command.  
    1. The $2 represent the second text following the command now.   
1. Now run the script such that it takes the files with the extension `.amino.acid` and renames them to `.fasta`.  
```BASH
./rename.sh .amino.acid .fasta
```

The `./` is a way to tell the program to run