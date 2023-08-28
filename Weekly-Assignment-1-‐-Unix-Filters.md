Use the following fasta file from the genome of the oil degrading bacterium Oleispira antarcticus to answer the questions below. 

To do this assignment, you will need to

Log on to colossus.
Make a new directory for this assignment.
```{BASH}
mkdir Weekly1
```
Run the following curl command
```{BASH}
curl https://raw.githubusercontent.com/stechtmann/BL4300-5300/master/data/Weekly_Assignment_data/Oleispira_protein.fasta > Oleispira_protein.fasta 
```

Answer the following questions on the [Canvas Assignment](https://mtu.instructure.com/courses/1471241/quizzes/2587174)
1. How many sequences are in this file.  Hint: Use the grep command and remember the structure of the fasta file.  
1. What was the code that you used?  
1. Copy the first 10 lines of the fasta file.  
1. How did you do that?  
1. Copy the last 10 lines of the file.  
1. What code did you use for that?  
1. Are there any duplicated monooxygenases? If so, how many? (Hint: use grep to search for lines with monooxygenase and use cut, sort, uniq or a combination of them to determine how many).  
1. How did you answer question 7   
1. What is the gene ID for the chaperonin GroEL in this genome? (Hint the gene ID starts with WP).  
1. What code did you use to answer questions 9.   