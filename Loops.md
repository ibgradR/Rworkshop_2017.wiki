Loops are a useful way to repeat a sequence of code under certain conditions, especially for highly repetitious code.

# for loop
To demonstrate a 'for loop', we will first consider a scenario where we want to repeat some bit of code with minor changes to each iteration.

```R
> print(paste("I am",2,"years old"))
[1] "I am 2 years old"
> print(paste("I am",3,"years old"))
[1] "I am 3 years old"
> print(paste("I am",4,"years old"))
[1] "I am 4 years old"
> print(paste("I am",5,"years old"))
[1] "I am 5 years old"
```
Instead of writing out the code for each line, we can use `for` to repeat or loop the code and change the necessary components.
```R
> for(age in 2:5){
+ print(paste("I am",age,"years old"))
+ }
[1] "I am 2 years old"
[1] "I am 3 years old"
[1] "I am 4 years old"
[1] "I am 5 years old"

```
Here, we are assigning the object `age` a different value (from 2 to 5) in each iteration of the loop and applying that value to the function within the loop. When all specified values of `age` have been used, the loop will stop.


# Nesting loops
If we have a matrix, we can nest loops within loops. 

As an example, let's set up a data frame with four columns of numeric data
```R
> a = rep(seq(1:10),10)
> b = runif(100,1,100)
> d = runif(100,1,100)
> f = runif(100,1,100)
> da = data.frame(a,b,d,f)
> head(da)
```
Note: `runif()` returns random numbers, so the data frame generated on your computer will probably not be the same as on another person's computer. Use `hist()` to see a histogram of each object, a, b,d,f.

The first column is a sequence of 1 through 10 that is repeated. We can set up a loop that will help us calculate the column-averages for columns 2 through 4, separated by the values of column 1.

```R
> for(i in 1:10){
+ db = subset(da,da[,1]==i) #we take a subset of data frame da based on the criteria that column 1 = i
+ print(paste("Stats for loop",i)) #print which iteration of the initial loop we are on
+ 
+ for(j in 2:4){ #our nested for loop
+ avg = mean(db[,j])
+ print(paste("Average of column",j,"=",avg)) #average of column j
+ 
+ }
+ }
```
The output will look similar to:
```R
[1] "Stats for loop 1"
[1] "Average of column 2 = 57.9"
[1] "Average of column 3 = 39.2"
[1] "Average of column 4 = 44.5"
[1] "Stats for loop 2"
[1] "Average of column 2 = 65.3"
[1] "Average of column 3 = 42.9"
[1] "Average of column 4 = 53.9"
```

#While loops
The function `while` will execute code in sequential order based on whether a variable satisfies some logical criteria. Once the variable does not meet the criteria (i.e. it is evaluated to `FALSE`) the loop ends. An initial value must be specified. For example:

```R
> i = 1 #initial value of i
> while(i < 30){
+ print(i)
+ i = i*3} #i increases three-fold for the next iteration of loop
[1] 1
[1] 3
[1] 9
[1] 27
```
The loop ends once `i` is greater than 30. 

#Repeat
Similar to `while()` the `repeat` function repeats a set of instructions until a criterion is met.
For example:
```R
> age = 5 #we set the initial condition to 5
> repeat{
+ print(paste("I'm only",age,"years old.",50-age,"to go!"))
+ age = age+5 #we advance the age by 5 for the next iteration
+ if(age >= 50){print(paste("I made it to",50))
+ break} #once the if() condition evaluates to TRUE then the loop will stop ("break")
+ }
[1] "I'm only 30 years old. 20 to go!"
[1] "I'm only 35 years old. 15 to go!"
[1] "I'm only 40 years old. 10 to go!"
[1] "I'm only 45 years old. 5 to go!"
[1] "I made it to 50"

```

#Building a dataframe from a loop
When necessary you can use a loop to populate a data frame.
```R
> a = round(runif(100000,1,75),0) #object with random numbers
> b = runif(10000,1,1000) #object with random numbers
> dd = data.frame(a,b)
```
We have now set up our source data as a two-column data frame with random numbers. 
```R
> df = data.frame() #set up an empty dataframe
```
Now we can execute a loop to calculate the mean value of dd's column 2 for each value of column 1.
```R
> for(i in 1:100){
+ dat = subset(dd,dd[,1]==i) #take a subset of original data where column 1 is equal to i
+ L = length(dat[,1]) #find the length (number of rows) of our subset data
+ if(L > 0){    #if there is actually data for our subset, then we can calculate various things (below)
+ avg = mean(dat[,2])
+ stdev = sd(dat[,2])
+ rang = max(dat[,2])-min(dat[,2])
+ df = rbind(df,c(i,avg,stdev,rang)) #in each iteration of the loop, we add a new row with the values of avg, stdev, rang that were calculated for this value of i.
+ }
+ else{next} #if there are no data where column 1 is equal to i, then we skip ("next") to the next value of i in the loop
+ }
```
You can plot your new dataframe
```R
> plot(df[,1:2],xlab="a",ylab="Mean")
```