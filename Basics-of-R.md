## What is R?

R is a free open-source computer language and environment for statistics and visualizations. It is a higher level language, meaning it makes assumptions and has intuitions to make the user experience simpler, however this is at the cost of computational speed.

## Let's take a look

### R
![](http://www.indiana.edu/~phonlab/R/WebsiteImages/With%20scripting%20window%20open.PNG)

### RStudio
![](http://www.sthda.com/sthda/RDoc/images/rstudio.png)

When you open R Studio you will see 4 panels
* Script editor: top left, where you write out and can save commands and workflow
 * to run commands from the script editor press <command-r> for Macs or <control-enter> for windows
* R Console: bottom left, the actual R inputs and outputs, text in here cannot be saved
 * to run commands from the R console, simply press enter
* Environment and History: top right, an easy way to identify all your R objects
* Plots and Help: bottom right, window where plots and help screens are generated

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

Lastly, there are R packages which are complex functions and commands that people have written for different tasks. These packages are a result of R's open-source, and usually if you need to do something, someone has written a package for it.

We will be using a common plotting package called `ggplot2` later in this workshop. In order to obtain a package and use a package the `install.packages()` and `library()` commands

```R
# First install the package
install.packages("ggplot2")

# ggplot2 is now installed on my computer, but sits dormant in the background until we tell R to access it
# and activate it in the current R environment

# to access a package you use the library() command and must be done each time
library(ggplot2)

# Help files are accessed the same way as for base R commands
?ggplot2
```

## Workspace and working directory
When importing or exporting data into R, it needs to know where to find files on your computer, this is called the working directory. Any thing that you want to import/export outside your working directory needs the entire pathway specified, or you need to change the working directory first.

```R
# To print your current working directory
getwd()

# To create a new working directory
setwd(/Users/KeithBG/R_Functions)
```

## Scripts (using them, saving them, loading them)
A script is a series of commands that is executed by R to achieve author's goals.
* In R, scripts are saved as .R files
* You can open and save them like any other file on your computer
* You can access other scripts within a script by using the `source()` command
* You can add comments, text in your script that R will not run, using a #

```
# By starting a line with a, #, R treats it as a comment and will ignore the text
# This is the method for making notes to yourself or other users of the script

# Set my working directory
setwd(Users/MyComputer/RWorkshop)

# Define my variables
a <- 4
b <- 8

# Do some math
my.math <- (a + b)^(b / a)  # I can also add short comments at the end of a line
my.math.rounded <- round(my.math)

# Write CSV file to my hard drive
write.csv(my.math.rounded)
```




## Scripting best practices
Scripts are the foundation of R, and you want them to be interpretable to yourself and others. This will make your results easily reproducible and interpretable. Like any language, it is important to learn the "grammar" and establish good habits early.

Google's R style guide is a good place to start, but there are also other blogs and websites to give you tips.
[https://google.github.io/styleguide/Rguide.xml](https://google.github.io/styleguide/Rguide.xml)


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

**Commenting Guidelines**
Comment your code. Entire commented lines should begin with # and one space.
Short comments can be placed after code preceded by two spaces, #, and then one space.
Again, comment your code. This is essential to remember what a script does, especially when you have not used it in a year and to make your scripts interpretable to other people.

**Lastly** be consistent. Pick a style for a script and stick with it. The earlier you incorprate consistently and style into your scripting, the better.
