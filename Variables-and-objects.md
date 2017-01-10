[To continue with the basics, you need to know that _functions_ perform actions. Function names can be recognized by the parentheses that follow them.  We will revisit this in the next section, but for now we will make use of a function called `class()`.]

## What is an object?

## What is a variable?

Variables are objects that hold information - just like variables in formulas (ex: the `x` and `y` in `x = 2*y`), they are nicknames for some to-be-determined value. In R, variable names have no meaning until you assign a value to them and can be recognized as words with no quotation marks around them.

```R
> grape <- "red"
```

## Vectors, lists, dataframes, matrices (class, as)

There are a certain number of data types that R recognizes.
* *numeric*: numbers, which R can perform arithmetic on among other things
* *character*: words, always designated by quotation marks
* *logical*: TRUE, FALSE, and NA, these words have special meaning to R
* Other ways of storing data (objects) you will frequently encounter include *matrix*, *data.frame*, and *array*.

The type of data you are working with affects what functions can be performed on them. `2 + 2` means something to R, but `2 + "2"` does not. You can always use `class()` to discover what type of data you are working with.

Try these functions:
```R
> is.numeric(2)
> is.numeric("two")
> class("two")
> class(is.numeric("two")) # a function inside of another function!
```

c(1,2,3) + c(5,6,7)

    > c(1,2,4,5)  
    [1] 1 2 4 5  
    > c(1,2,4,5)*3  
    [1]  3  6 12 15  
    > c(1,4,"seven")  
    [1] "1"     "4"     "seven"  
    > c(1,4,"seven")*3  
    Error in c(1, 4, "seven") * 3 : non-numeric argument to binary operator

1:10

1:10 > 3

trying to call strings but forgetting the quotation marks

> NAMESPACE VIOLATIONS (c or anything that's already a function, T, F, NA)

## Indexing using `[ ]`

