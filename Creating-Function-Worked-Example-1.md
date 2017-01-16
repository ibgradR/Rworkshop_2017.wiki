```R


## Our task here was to create a function which takes a dataframe of mixed column
## types and spits out only the columns which contain numeric data

## REMINDER: a dataframe can have columns of different data types, but everything
## inside a single column must be the same type (think of each column as a vector)

## To start, we're going to create some test data frames which we can run our
## function on, to make sure it behaves


## I've started by creating 4 vectors, all of length 40, two with character data, 
## and two with numeric data.
## This data represents 40 samples taken across 4 sites and across 3 years
## - we measured 2 things in these samples - weight and viral load


# We take a vector of 'Site1', 'Site2' etc and sample it 40 time
Site <- sample(c('Site1','Site2','Site3','Site4'), size=40, replace=TRUE)
# Run 'Site' after this in the console to have a look at it

# We generate 40 numbers ranomly selected, with a max of 10 and min of 1
# We generate from a uniform distribution
Size <- runif(40, min = 1, max = 10)

# We do the same for viral load but from a normal distribution with mean 5 and sd 1
ViralLoad <- rnorm(40, mean=5, sd=1)

# We create a 'Year' vector in the same way we made the Site vector above 
Year <- sample(c('2010','2011','2012'), size=40, replace=TRUE)

# We join these 4 vectors together to create a data frame 'TestFrame'
# We expect our function to only give us the 'Size' and 'ViralLoad' column back
TestFrame <- data.frame(Size, ViralLoad, Year, Site)

# Here we create another test data frame, with the same columns but in a different order
# We expect the same two columns back from this one as the first TestFrame
TestFrame2 <- data.frame(Year, ViralLoad, Size, Site)

# Here we create a matrix of all numbers. We want this to test our error checking
# (there is no point in allowig this function to handle matrices, as everything
# in a matrix has to be the same type (character, numeric, logical etc))
TestFrame3 <- matrix(1:110, ncol=11, nrow=10)


## On to creating the function!
# We call this new function 'NumericFilter' and expect it to only have one argument
# which is 'dataframe'
NumericFilter <- function(dataframe){
  
  # We start with an 'if' statement which will only trigger if the class of the 
  # argument we give to the function doesn't have a class type 'data.frame'
  # inside the 'if' statement is 'stop()' with an appropriate error message
  
  if(class(dataframe) != 'data.frame'){
    stop('Argument provided is not a dataframe')
  }
  
  
  # We first want to know how many columns there are to check in the dataframe
  # We store that information as a variable called 'NumberCols'
  NumberCols <- ncol(dataframe)
  
  # Next, we want to store a piece of information on each column
  # We need one piece of information per column
  # So, we create a vector with one element per column
  # (see 'length.out =  NumberCols)
  # we initially have 'NA' values in the vector, we will replace these in a moment
  NumericTracker <- rep(NA, length.out = NumberCols)
  
  # We now use a for loop to go over each column in the dataframe
  # We pluck out the column and call it 'FocusColumn'
  # We then ask whether 'FocusColumn' is numeric
  # This will give us either a 'TRUE' or 'FALSE' value
  # We use these 'TRUE' or 'FALSE' values to replace the 'NA' values in our 
  # 'Numeric Tracker' vector
  for(column in 1:NumberCols){
    
    FocusColumn <- dataframe[,column]
    
    NumericTracker[column] <- is.numeric(FocusColumn)
    
  }
  
  # Our 'NumericTracker' vector is now a series of 'TRUE' or 'FALSE' where
  # TRUE means the column was numeric, FALSE means it was not
  # e.g. if the 3rd column was numeric, the 3rd value in 'Numeric Tracker'
  # will be TRUE

  # We now use this vector of TRUE or FALSE to subset out original dataframe
  # We ask for all rows, and by providing a vector of TRUE or FALSE, the square-
  # brackets will only pull out columns which have a TRUE value corresponding to them
  # we call this subset 'OutPut'
  OutPut <- dataframe[,NumericTracker]
  
  # We now ask the function to spit out this 'OutPut' subset
  return(OutPut)
  
}

# We now test this function on our 3 test frames

# We expect 'Size' and 'ViralLoad' out of the first 2 frame

NumericFilter(dataframe = TestFrame)
NumericFilter(dataframe = TestFrame2)
# Success on both these fronts!
# (Have a think about why the order is reversed)

# This one we expect to throw an error because it's a matrix
NumericFilter(dataframe = TestFrame3)
# It does. Crushing it.


```