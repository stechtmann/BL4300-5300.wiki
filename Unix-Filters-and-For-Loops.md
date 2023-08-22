# Pre class reading

Computing Skills for Biologists Chapter 1 - Unix
Sections 4 - 6 from [Software carpentry Unix shell introduction](https://swcarpentry.github.io/shell-novice/01-intro.html)  


# Class notes

Today's class we'll cover 
1. how to use common unix filters such as `cut`, `sort`, `uniq` an how to pipe those together to perform data processing.
1. For loops
1. While loops
1. how to create basic executable programs in bash

# In class activities.

## Filters Review

### grep 

The grep command is a pattern finding command.  This allows you to find  a specific string and print the lines from the file that contain that specific string.  It also allows you count  how many times that specific string is found.

Let's pull just the sequence names  out.

```{BASH}
grep '>' WA1.fasta
```

Let's count how many sequence names we have in this file.
```{BASH}
grep -c '>' WA1.fasta
```

### cut
`cut` allows you divide a line into specific segment.
You can think about this kind of a like a `.csv`.  `.csv` files have commas that separate values in a line.  The cut command will separate the line into different values and the `cut` command allows you to extract a specific part of the lines.

Using the `WA1.fasta` file let's separate the lines of the names based on spaces as the delimiter and extract the first column.
```{BASH}
grep '>' WA1.fasta | cut -d ' ' -f 1
```
Let's extract the from the third field to the end
```{BASH}
grep '>' WA1.fasta | cut -d ' ' -f 3-
```

### sort

The `sort` command will order the lines in a file alphabetically or numerically.

Let's sort the output from the previous command to see if there are any sequences that came from similar species.

```{BASH}
grep '>' WA1.fasta | cut -d ' ' -f 3- | sort
```

### uniq
The `uniq` command will de-replicate the output of a file so that all entries that if a line is the same as the one above it, `uniq` will remove the duplicate entry.  With the option flag `-c` you can count how many instances of the repetitive line were found.

Let's count repetitive entries after sorting.


```{BASH}
grep '>' WA1.fasta | cut -d ' ' -f 3- | sort| uniq -c
```

## For loops and while loops

Some times you want to run the same command over and over again on a series of files.  You can use for loops to perform the same function in an iterative manner.

We're going to work with a directory that contains several fasta files.

```{BASH}
wget https://github.com/stechtmann/BL4300-5300/raw/master/data/In_class/lots_o_fastas.tar.gz
```

This file is zipped `.gz` and tarred `.tar`.  Using `tar` allows you zip multiple files together. To unzip and untar the file we need to run the following command:
```{BASH}
tar -xzvf lots_o_fastas.tar.gz
```

The idea of a `for` loop is to perform the same function for every file or object in a directory.

We're going to start with using a for loop to rename a number of files.

Sometimes people will name fasta files different things `.fasta`, `.fa`.  Sometimes if the fasta file contains amino acids people will name them `.aa` or `.faa`.  We have downloaded data from four different places.  They are all fasta files that contain amino acid sequences.  We want to have all of the files have the same extension of `.fasta`.

To rename a file, you can use the `mv` filter.  This will move a file.

```{BASH}
mv Athal0000.faa Athal0000.faa.fasta
```

We can use a `for` loop to do this overall of the files with the `.faa` extension.
```{BASH}
for file in *.faa
do
mv $file $file.fasta
done
```
We will have to do the same things for `.fa` and `.aa`

**Write a for loop to rename all of the files**

Let's now write a for loop to count all of the sequences in each file.

```{BASH}
for file in *.fasta
do
echo $file
grep -c '>' $file
done
```
## Creating executable scripts.

We can use these basic filters to write programs that can be used.  To do this we are going to create a text file that we can fill with the code that we want to run. What we are going to write is a bash script, which often has the `.sh` extension.

### Make your bash script
```{BASH}
nano count_fasta.sh
```
This will open up an empty file in a text editor.  

To tell the computer that this is a program we will start the file off with `#!/bin/bash` which is used to tell the computer which language the program is written in.

We will then fill this with the for loop we wrote before

```{BASH}
#!/bin/bash
for file in *.fasta
do
echo $file
grep -c '>' $file
done
```
Then type `ctrl-x` to save the file.

You now need to tell the computer that this text file can run or executed to do this we will use the `chmod` command

```{BASH}
chmod +x count_fasta.sh
```
To run the command you will call the interpreter for the language `bash`

```{BASH}
bash count_fasta.sh
```
