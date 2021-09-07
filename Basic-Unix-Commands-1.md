# Pre-class reading
**Required Reading**  
Chapter 1 in the Computing Skills for Biologists up to 1.6

**Helpful**  
[Software carpentry Unix shell introduction ](https://v4.software-carpentry.org/shell/index.html)  (Introduction, Files and Directories, Creating and deleting)   
[Software Carpentries Unix Shell - Sections on Pipes and Filters and the secure shell](https://v4.software-carpentry.org/shell/index.html)  
For the secure shell section only watch the video to ~6:20.  

# Class notes
* Remotely logging onto a server.
  - [MTU remote login instructions](https://michigantechit.teamdynamix.com/TDClient/KB/ArticleDet?ID=53584)
* Paths.
* Creating files and directories.
* Text editors.  
* Navigating through directory structure.

# In class assignment

**Important: [unix cheat sheet](https://files.fosswire.com/2007/08/fwunixref.pdf)**

*Remotely logging on to colossus*  
-  If using a windows computer use putty to log on  
  - the server name is `colossus.it.mtu.edu`  
  - Your username is your mtuid
  - Your password is your mtu password
-  If using a mac or linux computer, use terminal and enter the following.
```{BASH}
ssh username@colossus.it.mtu.edu
```
Then enter your mtu password.  
Note:  the cursor may not move when typing in your password.

## Basic Unix Commands
### Confirm the username under which you are logged in.
```{BASH}
whoami
```

### Determine your current working directory
```{BASH}
pwd
```

### Determine the files that are in your working directory
```{BASH}
ls
```
### Change directory to your Desktop 
```{BASH}
cd Desktop
```

### Change directory back up to your home directory (`~`)
```{BASH}
cd ..
```

### Create a directory
- make a directory called week 1
```{BASH}
mkdir week2
```

### Change directories into the new directory
```{BASH}
cd week2
```

## Downloading files

When handling sequencing data there are a few key data types that are contained within plain text files.
1. Fasta files (`.fasta`) - contains a name set off by `>` followed by the sequence on the next line.
2. Genbank files(`.gb`) - contain sequence and metadata about the sequence.
3. Fastq files (`.fastq`) - contains a name set off an `@` followed by the sequence on the next line followed by the quality scores on third line 

### Downloading files with `curl`

To download files off of the internet, you can use the command `curl`.  The basic structure of a curl command is 

```{BASH}
curl url > filename
```
Let's download a fasta file to work with for today's activities.

```{BASH}
curl https://raw.githubusercontent.com/stechtmann/BL4300-5300/master/data/Weekly_Assignment_data/WA1.fasta > WA1.fasta

```

### Check to see that your file is now in your directory
```{BASH}
ls
```
## Looking at your file

To see the contents of your file on the command line you can look at the top lines using the `head` command, the last lines using the `tail` command or scroll through the file using the less command.

### look at the top few lines of the file with the `head` command
```{BASH}
head WA1.fasta
```

### look at your whole file with the `less` command.
```{BASH}
less WA1.fasta
```
to exit the less command hit the `q` key.

## Editing text files 

### Edit your file with the text editor `nano`
```{BASH}
nano WA1.fasta
```
ctrl-x will close and save the file.

## Unix Filters

Filters are commands that are helpful for processing text files.  The input for these are text files and they will print an output as a text file.

The output from a filter can be saved to a file using the `>`.  You can add the output from a filter to an existing file using the `>>`.

Filters can be strung together into pipelines using the pipe (`|`)

### cat

The `cat` filter displays the lines of a file line by line.  This is the equivalent of printing the contents of a file on to the terminal screen.

```{BASH}
cat WA1.fasta
```

### tr

The `tr` command is a text replace command that will find a string and replace that string with another string of characters

Let's all of the characters to upper case

```{BASH}
cat WA1.fasta |tr "[a-z]" "[A-Z]"
``` 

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
