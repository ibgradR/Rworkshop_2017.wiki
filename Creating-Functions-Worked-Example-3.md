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

IndividualMeans <- RowMeans(TestFrame) # If we wanted to save these means as an object, this is how to do it

RowMeans(TestFrame2) # We see that our test frame with characters gives us the correct error

RowMeans(TestFrame3) # and we see that our test frame which is a vector also gives us the right error

```