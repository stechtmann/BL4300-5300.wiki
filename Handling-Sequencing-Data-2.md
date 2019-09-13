# Pre-class reading

# Class Notes
-  Review of handling sequencing data and data types
-  Introduction to BASH scripts
-  Introduction to for loops

# In class assignment
## Part 1 for loops and bash scripting 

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