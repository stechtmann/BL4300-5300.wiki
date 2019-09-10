# Pre-class reading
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

*Create a directory*
- make a directory called week 1
```{BASH}
mkdir week1
```

*Create a file*
- Create a file 
```{BASH}
nano ~/week1/paths.txt
```
-  Add to the `~/week1/paths.txt` file on Colossus and include the following in this file (one per line):
  - A relative path to your home directory on Colossus relative to your home directory
  - The absolute path to your home directory on Colossus
  - The relative path to your week1 directory relative to your home directory
  - The absolute path to your week1 directory
  - The relative path to another students directory relative to your home directory
  - The absolute path to another students directory  

-  Create another file called `~/week1/report.txt` with all of the commands that you've used to make the `paths.txt` file.  **Hint: the `history` command is helpful here.**  Please make note of steps where you were confused.  
