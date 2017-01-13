[To continue with the basics, you need to know that _functions_ perform actions. Function names can be recognized by the parentheses that follow them.  We will revisit this in the next section, but for now we will make use of a function called `class()`.]

## What is an object?

There are a certain number of _objects_ that R recognizes.  Objects are bits of information with certain properties, you can think of them like data types.
* *numeric*: numbers, which R can perform arithmetic on among other things
* *character*: words, always designated by quotation marks
* *logical*: TRUE, FALSE, and NA, these words have special meaning to R

The type of object you are working with affects what functions can be performed on them. `2 + 2` means something to R, but `2 + "2"` does not. You can always use `class()` to discover what type of data you are working with.

Try these functions:
```R
> is.numeric(2)
> is.numeric("two")
> class("two")
> class(is.numeric("two")) # a function inside of another function!
```

## What is a variable?

Variables are names you give objects.  They hold information and, just like variables in formulas (ex: the `x` and `y` in `x = 2*y`), they are nicknames for some to-be-determined value. In R, variable names have no meaning until you assign a value to them and can be recognized as words with no quotation marks around them.

For example, running:
```R
> grape
```
confuses R, because it has never seen that name before. It's not a thing yet, it has no value. However, you can run
```R
> grape <- "red"
```
Here we are assigning a _value_ to `grape` using an arrow `<-`.  If you then ask R what `grape` is by printing it like before, it will tell you that `grape` is a string of characters called `"red"`.
```R
> grape
[1] "red"
```
You can overwrite variables with new values.
```R
> grape <- "green"
> grape
[1] "green"
```
You can manipulate variables.
```R
> grape <- 2 # grape is equivalent to the number 2
> grape*grape
[1] 4
> ten.grapes <- 5*grape
> ten.grapes
[1] 10
```

## Conditionals

These basically pose a question (ex: is 3 greater than or equal to 10?), to which R lets you know if it’s TRUE or if it’s FALSE (ex: FALSE). These value can essentially be used to turn on and off elements. Common logical operators include:

|-------------+---------------------------------|
| < less than     | <= less than or equal to |
| \> greater than | >= greater than or equal to |
| == equals | != does not equal |
| \| or | & and |

| Question | Model | Response variable (RV) | Explanatory variable (EV) |
| --- | --- | --- | --- |
| Are a categorical EV and categorical RV independent of each other? | chi-square test | Categorical (2 categories) | Categorical (2 categories)
| Do two categories have different means? | t-test | Continuous | Categorical (2 categories)
| Do more than two categories have different means? | Analysis of variance (ANOVA) | Continuous | Categorical (>2 categories)
| What is the relationship between RV and EV? | Linear regression | Continuous | At least 1 continuous RV
| What is the relationship between RV and EV across different categories? | Analysis of covariance | Continuous | At least 1 continuous and 1 categorical EV

## Organizing objects

![](http://image.slidesharecdn.com/3-r-tutorial-data-structure-151030161143-lva1-app6892/95/3-r-tutorial-data-structure-2-638.jpg?cb=1446222296)

### Vectors

Vectors are one-dimensional lists - just a line of values (each one called an element). You can create vectors using the concatenate function `c()`.

```R
> a <- c(3, 6, 15, 20)
> a
[1] 3 6 15 20
> class(a)
[1] "numeric"
```
You can add new things to vectors.
```R
> a <- c(a,"thing") # note, we're using a variable to rewrite itself!
> a
[1] "3" "6" "15" "20" "thing"
> class(a)
[1] "character"
```
Notice that by adding a different type of data (a word instead of another number), you've changed the class of your vector. In other words, R no longer thinks of 3, 6, 15, and 20 as numbers but as text.

```R
> a <- c(3, 6, 15, 20)
> a + 4.5
[1]  7.5 10.5 19.5 24.5
> a*3 
[1]  9 18 45 60
> b <- c(a,"seven")
> b
[1] "3"     "6"     "15"    "20"    "seven"
> b*3  
Error in b * 3 : non-numeric argument to binary operator
```

### Matrices

Matrices are 2-dimensional vectors.

### Arrays

Arrays are matrices in more than 2 dimensions.

### Data Frames

Data frames are 

### Lists

Lists are collections of objects.  These objects can be anything.  The point of a list is that it can store together a bunch of different kinds of objects - strings, data frames, more lists, weird specialized objects like model outputs.  If variables are the named baskets you use to find your objects, lists are the garages that store your variables.

> NAMESPACE VIOLATIONS (c or anything that's already a function, T, F, NA)

## Indexing

### `[ ]`

Vectors are 1-dimensional - you need one piece of information (index) to locate an element.  You can build a vector with the function `c()`.

```R
# build a vector called ten storing the values 1 through 10
ten <- c(1,2,3,4,5,6,7,8,9,10)

# another way to do this is
ten <- c(1:10) ## this is a little shortcut to 

# return the sixth value stored in the vector
ten[6]
```

### `[ , ]`, `[ , , ]` and beyond

Matrices are 2-dimensional - you need two piece of information (what row and what column) to locate an element.  Every row is a vector.  Every column is a vector.

Arrays can have more than 2 dimensions.  All this means

### `[[ ]]`

Use double brackets for lists the way that you use single brackets for vectors.  You can use



```R
# store in a list called "stuff":
#   a vector containing the numbers 66 through 101
#   the word "second"
#   the data frame iris


# return in one line of code the 18th element of that first vector

```

## Scripting best practices

**Naming variables**
Don't use underscores ( _ ) or hyphens ( - ) in identifiers. Identifiers should be named according to the following conventions. The preferred form for variable names is all lower case letters and words separated with dots
 * GOOD: avg.clicks 
 * OK: avgClicks 
 * BAD: avg_Clicks

**Spacing**
Place spaces around all binary operators (=, +, -, <-, etc.). 
Do not place a space before a comma, but always place one after a comma. 

```R
# GOOD
tab.prior <- table(df[df$days.from.opt < 0, "campaign.id"])
total <- sum(x[, 1])
total <- sum(x[1, ])
```

**Indentation**
When indenting your code, use two spaces. Never use tabs or mix tabs and spaces. 

**Lastly** be consistent. Pick a style for a script and stick with it. The earlier you incorporate consistently and style into your scripting, the better.
