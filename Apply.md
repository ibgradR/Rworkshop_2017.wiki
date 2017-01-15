`apply` is an incredibly useful function that when exploited, is a useful, and sometimes more elegant and computationally efficient, way of writing iterative loops.

There are many different versions of flavours of `apply` such as `apply`, `tapply`, `mapply`, `lapply` just to name a few. One of the biggest difference among them is that they have different functionalities.

## apply ("iterating" a function)

Let's first create a matrix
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
1. Using apply and the "iris" dataset, find the column means, max and mins for each of the four floral traits, and put them in the same data frame.

It turns out that these functions are so useful that functions have been written for the exact same functionality that are equivalent to `apply`. `colSums` and `rowSums` are such functions that use `apply` to perform sums along columns and rows respectively.

```R
colSums(neo)
rowSums(neo)
colMeans(neo)
```

## tapply
If you would like to apply an operation / function on different levels of a factor (rather than rows or columns of a ), `tapply` would be the right apply for you.

Let's simulate a data set
```R
fakeData <- data.frame(Species = rep(c("A", "B", "C"), 8),
                       Phenotype = rnorm(24))
```
Say I would like to find the mean or max value for phenotype for each of the species



## lapply (Apply a Function over a List or Vector)
lapply is the most similar to a for loop, as it allows you to apply a function over a vector or list you supply.

```R
lapply(X = 1:4, FUN = function(x){x +3}) 

lapply(X = list(1,2,3,4), FUN = function(x){x +3}) 
```

In this case, for each value of the vector / list you are supplying,  `lapply` is adding 3 and return them in the form of list (in the same order as the list you supplied)

### Exercise 3:
Using `lapply`

1. Create a list of mean `Petal.Length` for each of the species in the dataset "iris".

2. Create a list of mean `weight` for different feed regimes in the dataset "chickwts"

Again, there are many different versions of `apply`, and you may find some useful to your work, while others perhaps less useful. The `apply` documentation provides good explanations for how each of them work, but the overall idea of iterating over a particular vector, list or factor is a good takehome message


## Extra information
http://stackoverflow.com/questions/3505701/r-grouping-functions-sapply-vs-lapply-vs-apply-vs-tapply-vs-by-vs-aggrega


