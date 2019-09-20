# Pre-class reading
No pre-reading

# Class Notes
-  Review of handling sequencing data and data types
-  Introduction to BASH scripts
-  Introduction to for loops


# In class exercise
## Review of Friday's exercise

- Install biopython packages for use with the script.  Biopython is a set of freely available tools for processing biological data in python.

```{BASH}
pip install --user biopython
```

1. Now we will run the script to convert the `A.thaliana_ch4.gbk` file to a fasta called `A.thaliana_ch4.fasta`
```BASH
python genbank_to_fasta.py A.thaliana_ch4.gbk A.thaliana_ch4.fasta
```

## For loops and bash scripting

### Download data
- Download the tar archive containing all of the chromosomes of *A. thaliana*
```{BASH}
wget https://github.com/stechtmann/BL4300-5300/raw/master/data/In_class/lots_o_genbank_files.tar.gz
```
- untar the file
```{BASH}
xvzf lots_o_genbank_files.tar.gz
```
- write a for loop to convert all of the genbank files into `.fasta` files
```{BASH}
cd lots_o_genbank_files
```
### Using a for loop
```{BASH}
for files in *.gbk
do
     python ~/in_class_assignments/handling_sequence_data/genbank_to_fasta.py $files $files.fasta
done
```
- This gives you a bunch of files with the extension `.gbk.fasta`

### Updating the for loop
- Let's modify the script to make the right extension
- Start by removing the `.gbk.fasta` files
```{BASH}
rm *.gbk.fasta
```

- modify the for loop
```{BASH}
for files in *.gbk
do
     python ~/in_class_assignments/handling_sequence_data/genbank_to_fasta.py $files ${files/%.gbk/.fasta}
done
```
- The `%.gbk` tells to remove that from the file name and replace with the following

### Turning a for loop into an executable script
- Let's turn this into an executable
```{BASH}
nano all_convert.sh
```
- Inside of nano include the following

```{BASH}
#!/bin/bash
for files in *.gbk
do
     python ~/in_class_assignments/handling_sequence_data/genbank_to_fasta.py $files ${files/%.gbk/.fasta}
done
```
- Use ctr-X to save this file.
- Now we must allow for execution of all_convert.sh
```{BASH}
chmod +x all_convert.sh 
```
- Now run the script
```{BASH}
./all_convert.sh
```
### A more flexible executable
- This script is very static and can't be broadly used without editing the script
- Let's make this more useable by using 
- Use nano to make the following changes to all_convert.sh
```{BASH}
#!/bin/bash
for files in *$1
do
     python ~/in_class_assignments/handling_sequence_data/genbank_to_fasta.py $files ${files/%$1/$2}
done
```
1. The following things are import to know about this for loop.  
    1. The first line is known as the shebang `#!/bin/bash` and defines the path to the interpreter which will then describe the language in which the program is made.  
    1. The `$1` is a position argument.  This allows us to change what we search for and use in our for loop easily and define what we want to put there by the first text following the command.  
    1. The $2 represent the second text following the command now.   
1. Now run the script such that it takes the files with the extension `.gbk` runs the python script and saves them as `.fasta`.  
```{BASH}
./all_convert.sh .gbk .fasta
```

## Other Activities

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