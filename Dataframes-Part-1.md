# Dataframes Part 1:  Dataframe Structure

## What is a dataframe?

Dataframes are two-dimensional objects used to store data.  Matrices are also 2D but can only store a single data type (usually numeric).  Dataframes are more flexible and can store multiple data types (numeric, character, logical, etc).  

Each location in a dataframe is referred to as a cell or element.  


## Where do dataframes come from?

### Dataframes from the built-in datasets package

The built-in package `datasets` contains many dataframes that can be used to try out functions.  Many other packages also come with dataframes.  To see what dataframes are available from `datasets`:

> data()

To see all available dataframes (from base and installed packages):

> data(package = .packages(all.available = T))



### Loading a dataframe from a file
read.table
read.csv

### Creating a dataframe from scratch

## Checking out your dataframe
Once you've loaded or created a dataframe, you'll want to take a look at it.  You can print it and look at the whole thing, of course, but often you might be working with datasets that are too large to make this convenient.  

## Referring to dataframes and portions of dataframes
Dataframes are objects and should be assigned names according to the naming conventions we previously dicussed

