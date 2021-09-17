# Class Outline
1. Data Structures
1. Conditional Branching
1. Working with files
1. Importing Modules

# In Class Activity
## Python Cheat Sheet
[Cheat Sheet](http://sixthresearcher.com/wp-content/uploads/2016/12/Python3_reference_cheat_sheet.pdf)
## Data Structures

### Lists
Lists are sets of values that are ordered in a collection where the values are separated by commas and are defined by the surrounding values.  Lists are enclosed in brackets `[`.

```{python}
my_list = ["names", 23, "green", False]
```

You can access specific values with in the list by calling the number of the value in the list.
```{python}
my_list[1]
my_list[1:2]
```
You can overwrite values in the list.
```{python}
my_list[1] = 2.3
```

#### Key functions of lists

#### append 
`append` adds a new value to the list
```{python}
my_list.append(25)
```
#### copy 
`copy` makes a copy of the list
```{python}
new_list = my_list.copy()
```

#### count
`count` counts the occurrences of a value in the list
```{python}
my_list.count("green")
```

#### index
`index` returns which number in the list is the value
```{python}
my_list.index("green")
```
#### sort
`sort` orders the list
```{python}
list2 = [1,5,99,4,333,44,7]
list2.sort()
```

#### reverse
`reverse` orders the list from highest to lowest
```{python}
list2.reverse()
```

### Dictionaries

Dictionaries are unordered lists in which the elements are indexed by keys.  Similar to a real dictionary with the word (key) that corresponds to a definition (element).

Let's practice creating a dictionary of genome names and genome sizes.

```{Python}
# Create a dictionary the {} indicate a dictionary
GenomeSize = {"Homo sapiens":3200.0, "Escherichia coli":4.3, "Arabidopsis thaliana":157.0}

# Calling the dictionary will output the whole dictionary
GenomeSize

# You can call a particular key
GenomeSize{"Escherichia coli"}

# You can add values to the dictionary
GenomeSize["Saccharomyces cerevisia"] = 12.1
```

You can also create a list of keys and list of values

```{Python}
GS.keys()
GS.values()
```

### Tuples

Tuples are similar to lists but they values in the object can't be changed like in lists.

### Sets

Sets are lists that have no duplicate entries.

You can convert lists into sets.

```{python}
a = [5,6,7,7,8,9,9]
b = set(a)
b
```
You can also call a set by placing a comma separated list in curly brackets ({})
```{python}
c = {3,4,5,6,10}
```
One advantage of sets is that you can look for the intersection (`&`), the union (`|`) and the difference (`^`).

```{python}
a & b # intersection - What is shared between the two sets
a | b # union - The combination of the two sets
a ^ b # difference - What is found in only one sets.
```

## General Functions

Some common functions allow us to process data in python.

### `max` and `min`

These functions return the largest and smallest number in a string, list, or tuple.

### `sum`

This calculates the sum of items in a set.

### `in`

Tests for membership.  The expression x in s returns a true or false depending on if x is found in the string, list, tuple, or set.

```{python}
"s" in "string"
```

## Conditional Branching

You can write programs where the you can set logical conditions and if the logical conditions are met, then the program does one thing, if they are not met, the program will do another thing.

Here we're going to use the modulo operator (`%`).  This is mathematical operation that calculates the remainder after division.  For example if you divide 4 by 2, there is no remainder. Therefore `4%2` would be zero.  The modulo operator can be used to determine the remainder after division.

To demonstrate a simple `if` program we are going to write a program to determine if a number is divisible by a number.

Let's start by making a program that will determine if a number is divisible by 2.  If the number is divisible by 2, then the if condition will be met and the function will print "Divisible by 2".  If the `if` statement is not met, it will perform the `else` function and print "Not Divisible by 2"

```{python}
x = 2

if x % 2 == 0
    print("Divisible by 2")
else:
    print("Not Divisible by 2"
```

You can increase the branches in the program using the `elif` statement.  As soon as one of the elif conditions is met, the statements are executed and next statements are ignored.
```{python}
x= 17

if x % 2 == 0:
    print("Divisible by 2")
elif x % 3 == 0:
    print("Divisible by 3")
elif x % 5 == 0:
    print("Divisible by 5")
elif x % 7 == 0:
    print("Divisible by 7")
else:
   print("Not Divisible by 2, 3, 5, 7")
```

## Working with Files

There are some times where you want to open and use the contents of a file in a python program.  For example, if we are working with a .fasta file, we might want to do some thing with it and not have to copy it into our python program.

To work with files in python you must first open the file.

```{python}
f = open("mytextfile.txt", "w")
```

## GC Content program
Let's write a program to calculate GC content of a genome.

The first thing we need to do is to put our data in a place where google Colab can find it.  

For this exercise we're going to work with the *E. coli* genome.  

1. You can download it [HERE](https://github.com/stechtmann/BL4300-5300/raw/master/data/In_class/E.coli_genome.fasta).
2. Once downloaded you will need to open your Colab script and then click on the file icon on the left of the Colab page.  This will open up the files that you have access to.  This is linked to your google drive.  So you can access those files.  
3. Drag the `E.coli_genome.fasta` file to the files pane of Colabs.

The next thing we need to is build our script.

We need to open up the `E.coli_genome.fasta` file in python to be able to use it. Then we need to generate our program.

To open your file you'll need to create a string that is filled with the contents of the genome file.  To find out the path to the genome file.  Right click on the genome file and select `copy path`.  Then use this in your open() command to open the file in python. 
```{python}
Ch = open("/content/drive/MyDrive/BL2700/2021/Fall 2021/Ch_genome.fasta","r") #Open the file
data= Ch.read() #read the file as a string
Ch.close()
```
Now that you have the file what would you do to make a program to calculate G+C content.


