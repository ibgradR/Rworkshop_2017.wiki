The `apply` family of functions are an incredibly set of functions that when exploited, is a useful, and sometimes more elegant and computationally efficient, way of performing iterative tasks without having to write for loops.

There are many different versions of flavours of `apply` such as `apply`, `tapply`, `mapply`, `lapply` just to name a few. One of the biggest difference among them is that they have different functionalities, and they usually have different inputs and outputs (e.g., list, matrix or arrays). Because of this, I will only be covering the idea of these functions.

We will then give you a vignette of even more powerful functions that build upon the idea of `apply`

## apply ("iterating" a function)
`apply` is a function that was designed to deal with matrices. To illustrate its iterative properties, let's first create a matrix called `neo`. One example of this sort of data might be a site-by-species matrix, where the values of matrix may represent the abundance of a species at a site.

```R
> neo <- matrix(1:16, byrow = TRUE, nrow = 4)
> neo
     [,1] [,2] [,3] [,4]
[1,]    1    2    3    4
[2,]    5    6    7    8
[3,]    9   10   11   12
[4,]   13   14   15   16
```

Say that I want to find the means for each column, I could write a `for` loop to iterate across the columns 1 to 4 and run a function on its iteration (in this case, `mean`)

```R
> neoColMeans <- rep(NA, 4)
> for(i in 1:4){
>     neoColMeans[i] <- mean(neo[,i])
> }
> neoColMeans
    7 8 9 10
> neoRowMeans <- rep(NA, 4)
> for(i in 1:4){
>     neoRowMeans[i] <- mean(neo[i,]
> }
> neoRowMeans
    2.5  6.5 10.5 14.5
```
However, one can write this in an `apply` function. Here, all you need to provide is an argument `MARGIN=` which specifies the dimension along which `apply` will work. In this case, `MARGIN = 2` tells `apply` to implement the function (whereas `MARGIN=1` works for rows).

```R
> neoColMeans2 <- apply(neo, MARGIN = 2, FUN = mean)
> neoRowMeans2 <- apply(neo, MARGIN = 2, FUN = mean)
> neoColMeans2
    7 8 9 10
> neoRowMeans2
    2.5  6.5 10.5 14.5
```

### Exercise 1: Apply 
1. Using `apply` and the "iris" dataset, find the column means, max and mins for each of the four floral traits. Create a dataframe where the columns represent the different summary statistics (e.g., maxPetalLength).

It turns out that these functions are so useful that functions have been written for the exact same functionality that are equivalent to `apply`. `colSums` and `rowSums` are such functions that use `apply` to perform sums along columns and rows respectively.

```R
colSums(neo)
rowSums(neo)
colMeans(neo)
```

## tapply
We move on to another type of `apply` function. `tapply` is useful if you would like to iterate a function / task based on different levels of a factor (rather than rows or columns of a matrix). For example, one might have data for a particular phenotype for populations of three different species.

Let's simulate a data set
```R
> fakeData <- data.frame(Species = rep(c("A", "B", "C"), 8),   # Create 8 individuals each of Species A, B and C
                         Phenotype = rnorm(24)) # Assume each individual's phenotype is drawn from a normal distribution
```

Suppose I would like to find the mean or max value for phenotype for each of the species. I can use the `INDEX=` argument to specify the groupings by which I would like to apply function to operate.

```R
> meanPheno <- tapply(X = fakeData$Phenotype, FUN = mean, INDEX = fakeData$Species)
> meanPheno
          A           B           C 
-0.04189405  0.34059682  0.61025646 
```

As we have also learnt, we can write our own custom functions if none of the base functions satisfies your needs. 
```R
> myRedundantFunction <- function(x){
          sum(x) / length(x)
  }
> meanPheno <- tapply(X = fakeData$Phenotype, FUN = myRedundantFunction, INDEX = fakeData$Species)
> meanPheno
          A           B           C 
-0.04189405  0.34059682  0.61025646 
```

### Exercise 2

1. Using the `iris` dataset and writing your own function, calculate the difference in mean Petal.Length for each species with the mean Petal.Length across all species


## lapply (Apply a Function over a List or Vector)
`lapply` allows you to apply a function over a vector or list you supply. 

```R
lapply(X = 1:4, FUN = function(x){x +3}) 

lapply(X = list(1,2,3,4), FUN = function(x){x +3}) 
```
Notice how `lapply` produces a list where each element contains the results for each iteration? This can be quite useful if  you would like to keep each result that is produced separate, (for example, they might be in different formats and so cannot be combined). However, in some cases, you might want your apply function to aggregate your data into a common object.

Because `lapply` operates over vectors, one can also iterate over vectors that consist of characters / strings. In this case, we can use the different species names to subset a dataframe
```R
> head(fakeData)
  Species  Phenotype
1       A  1.3805012
2       B -0.7156619
3       C  0.4115467
4       A  1.8574053
5       B  0.2817729
6       C  1.8950119

lapply(X = c("A", "B", "C"), FUN = function(x){subset(fakeData, Species == x})
```

### Exercise 3:
Using only `lapply`:

1. Create a list of mean `Petal.Length` for each of the species in the dataset "iris". (Hint: What should you be iterating over)

2. Create a list of mean `weight` for different feed regimes in the dataset "chickwts"


## sapply (The simplifier apply)
`sapply` is a wrapper function of `lapply` that will simplify the results into a vector, matrix or array.

```R
> sapply(X = 1:4, FUN = function(x){x +3}) 
 4 5 6 7

> sapply(X = 1:4, FUN = function(x){matrix(c(x, x+3), nrow = 1)}) 
     [,1] [,2] [,3] [,4]
[1,]    1    2    3    4
[2,]    4    5    6    7
```




Again, there are many different versions of `apply`, and you may find some useful to your work, while others perhaps less useful. The `apply` documentation provides good explanations for how each of them work, but the overall idea of iterating over a particular vector, list or factor is a good takehome message


## Extra information
http://stackoverflow.com/questions/3505701/r-grouping-functions-sapply-vs-lapply-vs-apply-vs-tapply-vs-by-vs-aggrega


