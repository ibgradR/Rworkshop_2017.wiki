# Creating your own functions

In this section, we're going to break down some of the mystery behind functions, as well as practise the object types and manipulation we learned yesterday.

**Creating functions underpins many of the packages which are available in R** 

Understanding the basis of how they work is great for interpreting help files, error messages, and knowing when it might be best to hand code something, use a package, or write a new function.

## Parts of a function

Functions can take many forms, but the following is generic to basic data manipulation:
```R
MyFunction <- function(Input1, Input2, ...){
 
 if(... check inputs are of data type expected... == F){
  
  stop('Your error message here')

 }

 TempValue1 <- operation(Input1)

 TempValue2 <- operation(Input2)
 
 TempValue3 <- operation(TempValue1, TempValue2)

 return(TempValue3)

}
```

Where you would then use this function in the style ``` Value1 <- MyFunction(Input1 = MyData1, Input2 = MyData2) ``` with Value1 now equal to TempValue3 in the above.

There are some important things to note about this generic example:
* Whilst it is always best practice to specify ```(Input1 = MyData1, ...)``` you could also simply supply the inputs in the order the function expects them, with R assuming that you have matched the orders correctly. I would guard against this.
* The values inside the braces ```{}``` are not stored - that is you can't call up what 'TempValue2' was. It doesn't exist in the environment
* The ```return()``` argument is how you get things back out of the function. In **almost all cases** you should have your final line as ```return(...)```
* It is optional to put an error clause - or more than one - in your function, but is best practice to do so. I use the ```stop(...)``` function including an error message specifying the problem


## Example - building a mean function

In this example we're going to create a function to calculate a mean value for a vector of numbers.

We'll start with working through the example function, and then remove parts of it to show why each ingredient matters.


Take a look at the following chunk of code, try and figure out the parts, and then run it in R. (Nothing will happen just yet! Just check for no error messages).
```R

NewMean <- function(data){
  
  if(is.vector(data)==F){
    stop('Data is not in vector format')
  }
  
  if(is.numeric(data)==F){
    stop('Data is not numeric')
  }
  
  samplesize <- NROW(data)
  
  total <- sum(data)
  
  meanvalue <- total/samplesize
  
  return(meanvalue)
  
}

```

We've created a new function which expects a vector of numbers. The function finds out how many rows there are (sample size), adds up the value in each row (total), and then calculates the arithmetic mean from these pieces of information (meanvalue).

We have included two checks at the start of the function to make sure that the object given to the function is in the form expected (a vector of numerical values). If the object isn't a vector, or isn't numeric, the function presents an error and no mean is calculated.

We can test out the function we have created using some toy objects. We'll create a test vector of numbers, a test vector of character strings, and a test matrix of numbers to see how our function handles each.

```R
testv1 <- c(2,3,4,5,7,7,8,9)

testv2 <- c('two','three','four','five','seven','seven','eight','nine')

testv3 <- matrix(c(2,3,4,5,7,7,8,9),ncol=2,nrow=4)
```

Run the function (e.g. ```NewMean(testv1)```) on each of the three vectors.

Compare this to how the native R mean function ```mean(...)``` handles these three test vectors.

What are the differences? Have a think about which of these you might find more useful when handling your data.


### Mini-Exercise
Modify the original function in the following ways to see how the outcomes differ:
* Remove only the vector error check
* Remove only the numeric error check
* Remove the ```return(meanvalue)``` line

**If you are having trouble understanding any of these outcomes, now is the time to ask**

## Main Exercise

As revision from yesterday on different types of variables, objects, and using basic functions - look through this list of challenges and have a go at one or two, and see how far you get. This is freeform time for you to practise what you have learned. Some of the functions below are similar to the code you worked with yesterday.

**Try and think in very small steps. Don't be afraid to use google**

* Create a function which takes a dataframe of mixed numeric and character data columns, and returns only the columns which have numeric data

* Create a function which looks at two different dataframes and identifies if there are any columns identical between the two

* Create a function which takes an all-numeric dataframe and prints out the mean value for each **row** (e.g. you have 10 measurements per individual in separate columns, with each row corresponding to one individual).

Check out the commented example of the code we produced in class for the 3rd exercise here:

```R
# So we want to create a function which takes a data frame containing only numbers
# and gives us a mean value for each row in that data frame

# An example would be if we had measured the weights of x individuals, y times each
# we want a mean weight for each individual
# Our data is stored as a data frame with x rows (one per individual) and y columns
# (one column per measurement).

#The very first step is to create some test objects for the function
# so we can make sure it works how we expect

# Here, we create a test data frame of 10 columns, 40 rows, filled with 
# random numbers between 5 and 50
# we do this by creating a matrix and then turning it into a dataframe using 'as.data.frame()'
# the matrix takes 3 argument: the first is the data to fill it with
# the second and thrird are the number of columns and number of rows
# here, we create 400 data points between 5 and 50 using 'runif()' which stands for
# 'random uniform' - it randomly selects numbers from a uniform distribution between 5 and 50
TestFrame <- as.data.frame(matrix
  (runif(400, min=5, max=50)),
  ncol=10,nrow=40)

#We also create a second test vector which we intentionally put character data in
# as well as numbers, to make sure that our function has good error checks
# We do this by create TestVector2.1 , which is a vector of 3 character strings
# and create TestVector2.2, which is a vector of 3 numbers
# we then combine these into TestFrame2 using data.frame()

TestVector2.1 <- c('one','two','three')
TestVector2.2 <- c(3.74, 6.5, 8.92)
TestFrame2 <- data.frame(TestVector2.1,TestVector2.2)

#Finally we create a vector of numbers to also make sure our checks work, we do 
# this again using the 'runif' function: we have 30 data points randomly
# selected from a range between 1 and 100
TestFrame3 <- runif(30, min = 1, max = 100)


#Now that we have our test dataframes, we think about what we want the function to do

RowMeans <- function(dataframe){   # Here we name the function, and say what arguments we 
                                   # want it to take (here, one argument called 'dataframe)
  
  if(class(dataframe) != 'data.frame'){     # Here we create an error check
                                            # that asks the class of the argument,
                                            # and if it's not a 'data.frame'          
    
    stop('Data in not in dataframe format')    # we get this error message
  
    
    }   # This curly brace closes the 'if(){}' check above
  
  
  
  if(is.numeric(as.matrix(dataframe)) != T){    # Here we do another check - is the data numeric
                                                # dataframes are their own type so we turn it into a matrix
                                                # and then ask if that matrix is all numbers
                                                # if there were characters in the data frame, the matrix 
                                                # will be type 'character'
    
    stop('Data is not all numeric.')    # If the matrix isn't numeric, we get this error
  
    } # We close the code segment for this 'if' check.
  
  
  # If we each this point in the function, we definitely have given it an all-numeric data frame
  # as an argument
  
  # So, no we think about what we want this function to spit out
  # We want a mean for each row in the data frame
  # so, our end output should have as many values in it as there are rows in the data set
  
  # Here, we create a vector filled with 'NA' values, with 1 NA for each row in our data frame
  # the 'length.out=NROW(dataframe)' asks how many rows are in the data frame provided
  # and tells R to generate this many NA values
  OutPut <- rep(NA, length.out=NROW(dataframe))
  
  # Now that we have a vector to keep all of our mean values in, we can replace each NA
  # with the mean value from each row
  
  for(rows in 1:NROW(dataframe)){  # We do this with a for loop,
                                   # We start at 1, and go to up to the number of rows
                                   # in the dataset 
    
    OutPut[rows] <- mean(as.numeric(dataframe[rows,]))  # for each row number and take all the values
                                                        # in that row out of our data frame
                                                        # We use as.numeric to turn that into a vector of numbers
                                                        # which we have the same number of elements as we have columns
                                                        # in the data frame
                                                        # we then calculate a mean and store that
                                                        # in the corresponding element in our 'OutPut' vector
                                                        # i.e. the mean for row 5 of our data frame
                                                        # will be the 5th value in our 'OutPut' vector
    
  } # this curly brace closes the for loop
  
  #If the for loop confuses you, think of it as a short way of typing the lines:
  #   OutPut[1] <- mean(as.numeric(dataframe[1,]))
  #   OutPut[2] <- mean(as.numeric(dataframe[2,]))
  #   OutPut[3] <- mean(as.numeric(dataframe[3,]))
  #   OutPut[4] <- mean(as.numeric(dataframe[4,]))
  #   ....
  #  where the end number is the last row in our data set. It would achieve the same thing

  
  
  return(OutPut) # here, we tell the function to give us the OutPut vector so we can save it
  
}

RowMeans(TestFrame) # We now test our function on our 1st TestFrame, which is the one
                    # we want it to work with
                    # We see that is does!

IndividualMeans <- RowMeans(TestFrame) # If we wanted to save these means as an onbject, this is how to do it

RowMeans(TestFrame2) # We see that our test frame with characters gives us the correct error

RowMeans(TestFrame3) # and we see that our test frame which is a vector also gives us the right error


```

