`apply` is an incredibly useful function that when exploited, is a useful, and sometimes more elegant and computationally efficient, way of writing iterative loops.

There are many different versions of flavours of `apply` such as `apply`, `tapply`, `mapply`, `lapply` just to name a few. One of the biggest difference among them is that they have different functionalities.

## apply ("iterating" a function)

Let's first create a matrix
```R
> neoMatrix <- matrix(1:16, byrow = TRUE, nrow = 4)
> neoMatrix
     [,1] [,2] [,3] [,4]
[1,]    1    2    3    4
[2,]    5    6    7    8
[3,]    9   10   11   12
[4,]   13   14   15   16
```

Say that I want to find the means for each column, I could write a `for` loop to iterate across the columns 1 to 4 and run a function on its iteration (in this case, `mean`)

```R
> floralmean <- rep(NA, 4)
> for(i in 1:4){
>     floralmean[i] <- mean(iris[,i])
> }
> floralmean
5.843333 3.057333 3.758000 1.199333
```
However, one can write this in an `apply` function. Here, all you need to provide is an argument `MARGIN=` which specifies the dimension along which `apply` will work. In this case, `MARGIN = 2` tells `apply` to implement the function (whereas `MARGIN=1` works for rows).

```R
> floralmean <- apply(iris[,1:4], MARGIN = 2, FUN = mean) # we do this for the first 4 columns as the last column is Species name
> floralmean
Sepal.Length  Sepal.Width Petal.Length  Petal.Width 
    5.843333     3.057333     3.758000     1.199333 
```

### Exercise 1 
1. Create a 4x4 matrix and fill it with numeric values of 1 to 16 by row
2. Using apply, find the row sums and column means of this matrix

It turns out that these functions are so useful that functions have been written for the exact same functionality that are equivalent to `apply`. `colSums` and `rowSums` are such functions that use `apply` to perform sums along columns and rows respectively.

## tapply
If you would like to apply an operation / function on different levels of a factor, `tapply` would be the right apply for you.

```R
> floralmeans.tapply <- tapply(X = iris$Petal.Length, INDEX = iris$Species, FUN = mean)
> floralmeans.tapply
    setosa versicolor  virginica 
     1.462      4.260      5.552 
```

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


