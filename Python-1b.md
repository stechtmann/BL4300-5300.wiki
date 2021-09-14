# Required Reading
Chapter 3 in Computing Skills for Biologists (Basic Programming)

# Class outline
- Data structures
- Common Function
- Branching in Programming
- Loops
- Working with files

# In class activity

For the in class activity we're going to us [Google CoLab](https://research.google.com/colaboratory/) which allows us to use python notebooks.

## Python Basics

### Simple Calculations

Python can be used to do simple calculations.

N.B. The `#` symbol represents a comment from the programmer.  Python will ignore the text after the `#`.

```{Python}
2 + 2 # addition
2 * 2 # multiplication
3 / 2 # division
3 <= 27 # logical expressions
3 ** 3 # Exponents
2 * (3 ** 3) # nested calculations
"My string" # Strings are 
```

### Variable Assignment
Some times you want to save a number as an object that can be recalled.  This called a variable.  A variable is like a box that stores a value.

```{python}
x = 5
x
```
You can use this variable in calculations

```{pythhon}
x + x +10
```

You can also store strings as variables
```{python}
y = "the cell grew at a rate of "
z = "generations per hour"
y
z
```
You can mix the variables together.

```{python}
y + x + z
```

### Built-in Functions

Python has some very useful functions that are built in that allow you perform functions on the variables.

#### `len`
len calculates the number of length of a string.

```{python}
len(y)
```

#### `print`
`print` prints the variables in the string

```{python}
print(y)
```
### Strings

There are also some very useful functions to help in processing strings.  These can be added to the end of the string name to perform different analyses.

```{python}
mystring = "ATCGCCTTGACGC"
mystring.replace("T","U")
mystring.find("C")
mystring.count("G")
```

You can also use some of these split strings similar to the `cut` function in unix.
```{python}
newstring = " Homo sapiens "
newstring.split()
newstring.split("s")
newstring.strip()
```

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
#### cleear
`clear` removes the contents of a list
```{python}
my_list.clear()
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

### Tupes
## General Functions

## Conditional Branching

## Loops

## Working with Files