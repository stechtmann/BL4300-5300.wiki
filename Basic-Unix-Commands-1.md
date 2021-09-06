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

## Making files

When handling sequencing data there are a few key data types that are contained within plain text files.
1. Fasta files (`.fasta`) - contains a name set off by `>` followed by the sequence on the next line.
2. Genbank files(`.gb`) - contain sequence and metadata about the sequence.
3. Fastq files (`.fastq`) - contains a name set off an `@` followed by the sequence on the next line followed by the quality scores on third line 

### Create a fasta file

#### Create the file
- Create a file 
```{BASH}
nano ~/week2/TATAbox.fasta
```

#### Add text to your new file
```{BASH}
>TATA_box
TATAAA
```
ctrl-X and following prompts will save the file.

### Check to see that your file is now in your directory
```{BASH}
ls
```
## Looking at your file

To see the contents of your file on the command line you can look at the top lines using the `head` command, the last lines using the `tail` command or scroll through the file using the less command.

### look at the top few lines of the file with the `head` command
```{BASH}
head TATAbox.fasta
```

### look at your whole file with the `less` command.
```{BASH}
less TATAbox.fasta
```
to exit the less command hit the `q` key.

### Edit your `TATAbox.fasta` file
```{BASH}
nano TATAbox.fasta
```
Add the following to your file

```{BASH}
>Sigma_70
NTCNCCCTTGAA
```
## Exercise to for understanding paths
1. In the week1 directory make a file call `paths.txt`.
1. Add to the `~/week1/paths.txt` file on Colossus and include the following in this file (one per line):
    - A relative path to your home directory on Colossus relative to your home directory
    - The absolute path to your home directory on Colossus
    - The relative path to your week1 directory relative to your home directory
    - The absolute path to your week1 directory
    - The relative path to another students directory relative to your home directory
    - The absolute path to another students directory  
3. Create another file called `~/week1/report.txt` with all of the commands that you've used to make the `paths.txt` file.  **Hint: the `history` command is helpful here.**  
