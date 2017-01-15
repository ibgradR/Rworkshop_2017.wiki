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
* .variables = the variables that define how to iterate through the data frame you provide
* .fun = the function to apply to each iteration

But there are some other cool arguments such as
* ... = if there are additional arguments you would like to pass onto your function specified in `.fun`
* .parallel = this option allows multiple if the sequence of iteration
* .progress = provides a progress bar!

### Simple iteration



### Exercise 1
Using the bear dataset

1. For each unique species of bear, use `ddply` to calculate and return a data frame containing the maximum, mean and minimum latitude and longitude for each species

2. Generate a data frame containing the mean number of Bears species for each state. Use ONLY specimen-level observations (not fossil or photo).

### Nested iterations using more complicated `.variables` argument
However, let's say


### Exercise 2
Using the bear dataset,
1. For each state and bear, use `ddply` to calculate and return a data frame containing the maximum, mean and minimum latitude and longitude for each species

