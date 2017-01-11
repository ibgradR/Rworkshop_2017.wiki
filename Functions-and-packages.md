## Anatomy of a function

### Function

_Functions_ perform actions. You can recognize a function because they are followed by parentheses.

You can view the function by typing the function name

```R
> log
```

You run the function using parentheses

```R
> log()
```

### Arguments

Functions take _arguments_, which you write inside the parentheses. Arguments designate what information to perform the function's action on and any other settings the function has.

```R
> log(x=3) # has one argument x
[1] 1.098612
> log(x=3, base=10) # has two arguments x and base
[1] 0.4771213
```

### Value

The output of a function is its _value_.

```R
> log(x=3, base=10)
[1] 1.098612
> a <- log(x=3, base=10) # assigning this function's value to a variable
> a
[1] 1.098612
```



## Packages

Packages are thematically bundled functions.  The functions in a package are often written to perform very specialized actions.  These packages are a result of R's open-source, and usually if you need to do something, someone has written a package for it.

Examples of thematic packages:  
+ `ape`: Analyses of Phylogenetics and Evolution  
+ `vegan`: Community Ecology Package  
+ `wesanderson`: A Wes Anderson Palette Generator

There are two steps to being able to actually use any function that is bundled in a package.

### 1. *Install* the package

You need to download and install the package.  Once this is done, it's on your computer and you don't have to do this step again.  We'll need a package called `ggplot2` later on in this workshop.  You can install it using:

```R
> install.packages("ggplot2")
```

Notice our use of quotation marks.  What's the difference between running this and:

```R
> install.packages(ggplot2)
```

We'll actually need a few packages for the rest of this workshop: `plyr` and `reshape2`.

    > install.packages(c("plyr","reshape2"))


### 2. *Load* the package

To save on memory, R doesn't keep around every function from every package you've ever downloaded ready for you to use.  Every time you want to use a function in a package, you have to tell R you need it.

```R
> library(ggplot2)
```

Since you only need to do this once, it's best to put it at the very top of your script, run it once at the start of your session, and move on.

```R
# Here's an R script that I'm writing that I need a few packages for
# install.packages(c("ggplot2","plyr","reshape2"))
library(ggplot2)
library(plyr)
library(reshape2)
```

## Help files or `?`*function* or `help(`*function*`)`

If you need to find out more about a function (what arguments it takes, what value it returns) you can run:
```R
> ?log
```

or

```R
> help(log)
```

Documentation in R is really quite good once you know how to read it.  Let's start at the top:

### "log{base}"
In the upper-left hand corner, you see a function name followed by a word in squiggly brackets.

So if you're Googling around and come across the help file for a function you really want to use, you know what package to find it in.

### Description

### Usage
Notice there are more functions there than just the one we looked up (`log()`).

### Arguments
* Ordering. R picks up the arguments in order. If you are giving a function its arguments out of order or skipping certain arguments, you need to tell it what argument you're filling in.

```R
log(x=3,base=10)
log(3,10)
log(10,3)
log(10,x=3)
```

* Defaults.  Notice that some arguments are set ("=") in the definition of the function.  If you do not set it otherwise, R uses that value.

### Details
It could be the publication the function is based off of.

### Value

### Examples


## When you're lost

People who have coded for years still Google everything all the time.  Even little simple things.  Community-driven resources, like StackOverflow, are your friends.


> Exercise:
> Make a variable `everyOther` such that when I run
>    > everyOther
> it returns:
>    "1.1" "1.6" "2.1" "2.6" "3.1" "3.6" "4.1" "4.6" "apple"





## Introduction to R environment
When you begin R your environment is empty, as you create variables and objects they are saved by R into the environment.

To assign an R object use `<-` 

```R 
# Create a variable, a, with the value of 12
a <- 12
new.variable <- 48

# To call a variable simply type it 
a

# R can also perform mathematical functions on numbers or variables
12/2
a/2

# R uses standard mathematical order of operations rules
(a-2)^2
```

In addition to defining your own objects, R has many commands that can do work for you. Some commands take multiple arguments, and if you need help understanding how a command works type `?command_name` to access the help file. 

```R 
round(1.4536)
sum(1, 3, 5)
log10(13004)

# Create a sequence of numbers from 0 to 55 by 5's
seq(from= 0, to= 55, by= 5)

# See help documentation for seq command
?seq
```


## Workspace and working directory
When importing or exporting data into R, it needs to know where to find files on your computer, this is called the working directory. Any thing that you want to import/export outside your working directory needs the entire pathway specified, or you need to change the working directory first.

```R
# To print your current working directory
getwd()

# To create a new working directory
setwd(/Users/KeithBG/R_Functions)
```