Plyr is arguably one of the most powerful and flexible R packages. It is also a very new package, it was first released around 6 years ago (a very short time in terms of R packages), and its use has become ubiquitous, particularly in the data science community.

Despite its use by hardcore data scientists, it is NOT complicated at all, and relies on the basic ideas underlying for loops and apply functions. It's syntax, however, greatly simplifies the writing of code to solve iterative problems.

There is a more recent extension of the `plyr` package called `dplyr`. The latter extends plyr functionality greatly with more tools and is faster, but it has a whole different set of vocabulary and so we won't be covering it here.

As with the `apply` family of functions, the `plyr` package has a variety of different tools. Notice how the two letters differ? The first letter represents the input , whereas the second letter represents the output that the function returns (d = data.frame, a = array, m = matrix, l = list).

```R
# Some examples of plyr functions
ddply
daply
dmply
dlply
adply
amply
aaply
```

As you have probably guessed, despite the extraordinary diversity in plyr functions, they only differ in the way the input and output objects are manipulated and generated. For that reason, we will only be focusing on one example - `ddply`

## Anatomy of a `plyr` function
To get a sense of the syntax in the `plyr` package, let's look at the documentation for the `ddply`

```R
?ddply
```
The basic arguments of a plyr function are:
* .data = the data (in this case a data frame)
* .variables = the variables that define how to iterate through the data frame you provide (i.e., subset)
* .fun = the function to apply to each iterated subset of the data

But there are some other cool arguments such as
* ... = if there are additional arguments you would like to pass onto your function specified in `.fun`
* .parallel = this option allows multiple if the sequence of iteration
* .progress = provides a progress bar!

### Simple iteration
The heart of plyr is to define your own functions. In this case, the function will be applied on each iteration (which will be in the form of a subsetted data frame).

Using the iris dataset, say I am interested in iterating across each species, and calculating the min, max and mean values for one of the phenotypic traits.

Because you want all values to be returned, you can create a dataframe to store the results

```R
data(iris)
meanEverything <- function(df){
    data.frame(maxPetalLength = max(df$Petal.Length), 
               meanPetalLength = mean(df$Petal.Length),
               minPetalLength = min(df$Petal.Length))
}
```

To iterate by species (i.e., applying the function to subsets of the data by species), 

```R
floralsummary <- ddply(.data = iris, .fun = meanEverything, .variable = .(Species))
```
ddply automatically combines the results from all iterations AND provides the variable columns by which the iteration was performed (in this case "Species")

### Exercise 1
Using the "bear" dataset, write a for loop, and run a ddply function for each of the following tasks

1. For each unique species of bear, generate a data frame containing the maximum, mean and minimum latitude and longitude, and the number of states it occurs in.

2. Generate a data frame containing the mean number of Bears species for each state. Use ONLY specimen-level observations (not fossil or photo).

### Nested iterations using more complicated `.variables` argument
However, let's say one would like to iterate over a data set using combinations of more than 1 variable. One way would be  to write a nested for loop, but plyr makes things very easy

Let's create some fake data to check this out
```R
# Create some fake data, imagine there are two different populations for each of two species
fakeData <- data.frame(Species = rep(LETTERS[1:2], each = 4),
                       Population = rep(1:4, each = 2),
                       Phenotype = rnorm(8), stringsAsFactors = FALSE)

# Let's look at this data!
head(fakeData)

# Let's define a function that would perform a function on each iterated subset of the data
fakeDataMeaner <- function(df){
    data.frame(mean = mean(df$Phenotype))
}

# This thus iterates each population for each species
ddply(.data = fakeData, .variable = .(Species, Population), .fun = fakeDataMeaner)

```
Notice how it iterates all unique combinations of population within species? What would happen if the order of variables is reversed?

Now, what if the population identifier were not unique??


### Exercise 2
Using the "bear" dataset:

1. For each state and bear, use `ddply` to calculate and return a data frame containing the maximum, mean and minimum latitude and longitude for each species

