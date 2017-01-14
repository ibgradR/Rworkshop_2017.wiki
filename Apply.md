`apply` is an incredibly useful function that when exploited, is a useful, and sometimes more elegant and computationally efficient, way of writing iterative loops.

There are many different versions of flavours of `apply` such as `apply`, `tapply`, `mapply`, `lapply` just to name a few. One of the biggest difference among them is that they have very different outputs.

## apply
To illustrate how `apply` works, let's have a look at the iris dataset.

```R
> data(iris)
> head(iris)
  Sepal.Length Sepal.Width Petal.Length Petal.Width Species
1          5.1         3.5          1.4         0.2  setosa
2          4.9         3.0          1.4         0.2  setosa
3          4.7         3.2          1.3         0.2  setosa
4          4.6         3.1          1.5         0.2  setosa
5          5.0         3.6          1.4         0.2  setosa
6          5.4         3.9          1.7         0.4  setosa
```

Say that I want to find the means for each floral trait, I could write a `for` loop to iterate across the columns 1 to 4 and run a function on its iteration (in this case, `mean`)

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

It turns out that these functions are so useful that functions have been written for the exact same functionality that are equivalent to `apply`. `colSums` and `rowSums` are such functions that use `apply` to perform sums along columns and rows respectively.

### Exercise 1 


## tapply
If you would like to apply an operation / function on different levels of a factor, `tapply` would be the right apply for you.

```R
> floralmeans.tapply <- tapply(X = iris$Petal.Length, INDEX = iris$Species, FUN = mean)
> floralmeans.tapply
    setosa versicolor  virginica 
     1.462      4.260      5.552 
```

## mapply
This is a multivariate version of `apply`, which allows you to iterate across multiple 

```R
> mapply(rep, 1:4, 4:1)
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




## Extra information

http://stackoverflow.com/questions/3505701/r-grouping-functions-sapply-vs-lapply-vs-apply-vs-tapply-vs-by-vs-aggrega

