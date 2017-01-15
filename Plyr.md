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

## ddply 
To get a sense of the syntax in the `plyr` package, let's look at the documentation for the `ddply`

```R
?ddply
```

A plyr function has 
* .data = the data (in this case a data frame)
* .variables
* .parallel = this option allows multiple if the sequence of iteration


### Simple iteration


### Nested iterations using the `.variables` argument



### Exercise 1

For each species, calculate