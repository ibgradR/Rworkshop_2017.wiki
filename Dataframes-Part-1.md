# Dataframes Part 1:  Dataframe Structure

## What is a dataframe?

Dataframes are two-dimensional objects used to store data.  Matrices are also 2D but can only store a single data type (usually numeric).  Dataframes are more flexible and can store multiple data types (numeric, character, logical, etc).  

Each location in a dataframe is referred to as a cell or element.  


## Where do dataframes come from?

### Dataframes from the built-in datasets package

The built-in package `datasets` contains many dataframes that can be used to try out functions.  Many other packages also come with dataframes.  To see what dataframes are available from `datasets`:

    data()

To see all available dataframes (from base and installed packages):

    data(package = .packages(all.available = T))



### Loading a dataframe from a file
read.table
read.csv
txt csv other file types
headers
strings default to factors

### Creating a dataframe from scratch
From matrices
Rbind, cbind
merging

coercing a dataframe from a matrix


## Checking out your dataframe
Once you've loaded or created a dataframe, you'll want to take a look at it.  You can print it and look at the whole thing, of course, but often you might be working with datasets that are too large to make this convenient.  Let's take a look at chickwts.
Head, tail
Str, class 
Names
length
Sample
Order
Factors
unique
Finding NAs, duplicates



## Referring to dataframes and portions of dataframes
Dataframes are objects and should be assigned names according to the naming conventions we previously dicussed.  Each location in a dataframe is referred to as a cell or element.  Indexing is a very powerful tool used to call one or more elements from a vector, matrix, or dataframe.  In a dataframe, rows and columns can be referred to by number.  So in the dataframe practice, the index practice[3,4] would call the element in the 3rd row and 4th column.  By convention, when a subscript is left blank, it means 'all,' so practice[,4] would refer to all the rows in column 4, while practice[3,] would refer to all the columns in row 3.  Sequences and logical operators can also be used in indices.  

naming rows/columns

attach, with, $

# Subsetting
subset
which 
match
%in%
logical operators

