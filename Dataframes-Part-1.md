# Dataframe Structure

## What is a dataframe?

Dataframes are two-dimensional objects used to store data.  Matrices are also 2D but can only store a single data type (usually numeric).  Dataframes are more flexible and can store multiple data types (numeric, character, logical, etc).  



## Where do dataframes come from?

### Dataframes from the built-in datasets package

The built-in package `datasets` contains many dataframes that can be used to try out functions.  Many other packages also come with dataframes.  To see what dataframes are available from `datasets`:

    data()

To see all available dataframes (from base and installed packages):

    data(package = .packages(all.available = T))



### Loading a dataframe from a file

Typically you'll want to load dataframes into R from other sources, like data entry spreadsheets or databases.
read.table
read.csv
txt csv other file types
headers
strings default to factors

### Creating a dataframe from scratch

vec <- c(1,2,3,4,5,6,7,8,9)
mat <- matrix(vec, nrow=3)

Notice the matrix was filled by columns.  This is R's default convention.  We can also fill by row:

mat <- matrix(vec, byrow=T, nrow=3)

dat <- as.data.frame(mat)

colors <- c("red", "yellow", "blue", "green")
weights <- c(1.2, 3.4, 5.6, 7.8)
yummy <- c(TRUE, FALSE, FALSE, TRUE)

jellybeans <- data.frame(colors,weights,yummy)

Rows and columns can be added to an existing dataframe using rbind and cbind.  

You can also merge two dataframes that share entries into a single dataframe.


## Checking out your dataframe
Once you've loaded or created a dataframe, you'll want to take a look at it.  You can print it and look at the whole thing, of course, but often you might be working with datasets that are too large to make this convenient.  Let's take a look at 'chickwts'.

    dim(chickwts) # How big is this dataset?  
    class(chickwts) # What type of object is it?
    str(chickwts) # What is its structure?
    attributes(chickwts)

    head(chickwts)
    tail(chickwts)
    sample(chickwts)

    names
    factors
    unique

    Order
    Finding NAs
    duplicates



## Indexing and naming vectors within dataframes
Dataframes are objects and should be assigned names according to the naming conventions we previously dicussed.  Each location in a dataframe is referred to as a cell or element.  Indexing is a very powerful tool used to call one or more elements from a vector, matrix, or dataframe.  In a dataframe, rows and columns can be referred to by number.  So in the dataframe practice, the index practice[3,4] would call the element in the 3rd row and 4th column.  By convention, when a subscript is left blank, it means 'all,' so practice[,4] would refer to all the rows in column 4, while practice[3,] would refer to all the columns in row 3.  Sequences and logical operators can also be used in indices.  

naming rows/columns
    rownames(dat) <- c("first", "second", "third")
    colnames(dat) <- c("col1", "col2", "col3")
    dimnames(dat) <- list(c("f","s","t"), c("f","s","t"))


attach, with, $

### Negative Indexing
One cool feature of indices in R is that negative indices can be used to remove elements from vectors and rows or columns from matrices and dataframes.

z <- c(3,4,5,6,7)
z[3]
z[-3]
y <- z[-3]

datmin <- dat[-1,] # Remove the first row.


# Subsetting
Frequently you will find yourself wanting to perform operations on parts of dataframes rather than the whole thing.  There are several functions for subsetting, including `subset`, `which`, `match`, and `%in%`.

For example, returning to our example dataframe jellybeans, we may want to create a new dataframe that contains only those rows of jellybean which are yummy.

    yummybeans <- subset(jellybeans, yummy==T)



