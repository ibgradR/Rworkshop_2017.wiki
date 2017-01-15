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

#if else
A useful function within loops is the `if else` function. Within an `if` function we can specify a logical operator, and then give instructions for what to do when the statements evaluate to TRUE.
```R
> a = 10
> if(a<=10){print("hooray")}
[1] "hooray"
```
If the statement evaluates to TRUE and we have not specified instructions for what to do (i.e. we have not included an `else` statement), we will not get anything returned. With an `else` statement, we can specify what R should do in the situation where are statement evaluates to FALSE.
```R
> a = 20
> if(a<=10){print("hooray")}else{"booooo"}
[1] "booooo"
```
It is also possible to nest if else functions within other if else functions.
```R
> a = 2
> if(a <= 10){if(a > 3){print("intermediate")}else{print("small")}
+ } else{print("large")}
[1] "small"
```


#Repeat
Similar to `while()` the `repeat` function repeats a set of instructions until a criterion is met.
For example:
```R
age = 5 #we set the initial condition to 5
repeat{
print(paste("I'm only",age,"years old.",50-age,"to go!"))
age = age+5 #we advance the age by 5 for the next iteration
if(age >= 50){print(paste("I made it to",50))
break} #once the if() condition evaluates to TRUE then the loop will stop ("break")
}
```
Output will look like:
```R
[1] "I'm only 30 years old. 20 to go!"
[1] "I'm only 35 years old. 15 to go!"
[1] "I'm only 40 years old. 10 to go!"
[1] "I'm only 45 years old. 5 to go!"
[1] "I made it to 50"
```

# Nesting loops
In some situations, we may need to have loops within loops. 

As an example, let's set up a data frame with 1 column of factors ("red","green","blue") and two columns of numbers as our measurements for some parameter.
```R
colors = c("red","green","blue","red","green","blue") #three colors, each repeated twice
value1 = sample(100,6) #choose 6 random numbers
value2 = sample(100,6) #choose another 6 random numbers

df = data.frame(colors, value1, value2) #make data frame with colors and values 1 & 2
head(df) #verify the data frame looks good
```
In our data frame we have multiple measurements of value1 for color, and multiple measurements of value2 for each color. We can set up a loop that will calculate the mean value of value1 and mean value of value2 for each color.

```R
for(i in c("red","blue","green")){   #instead of specifying a numeric sequence, we can tell the loop to run through this array of factors

db = subset(df,df[,1]==i) #make a data frame 'db' that is a subset of data frame 'df', which selects only the rows where the color factor is equal to i
print(paste("Stats for",i)) #print a statement to let us know which color the loop is using

		for(j in 2:3){       #our nested loop, uses variable 'j' in a numeric sequence from 2 to 3
			avg = mean(db[,j]) #each iteration of nested loop calculates the mean value of the 'j' column of data frame 'db'
			print(paste("Average value of",j-1,"=",avg)) #prints the "Average of value 'j-1' = ... "
				} #closing bracket for second loop
				} #closing bracket for first loop
```
The output will look similar to:
```R
[1] "Stats for red"
[1] "Average of value 1 = 33.5"
[1] "Average of value 2 = 88.5"
[1] "Stats for blue"
[1] "Average of value 1 = 52.5"
[1] "Average of value 2 = 91.5"
[1] "Stats for green"
[1] "Average of value 1 = 44.5"
[1] "Average of value 2 = 37"
```

#Building a data frame from a loop
We can also build a data frame from a loop (especially useful in the case used for in the "nesting loops" example above.

As an example, we will use the data frame 'df' from the previous example. 
```R
head(df) #verify df looks the same as before
```
Output should look similar to:
```R
  colors value1 value2
1    red     16     83
2  green     65     11
3   blue     53     98
4    red     51     94
5  green     24     63
6   blue     52     85
```

Now we can establish a new, empty data frame to be filled during our loop
```R
> df.new = data.frame() #set up a new, empty data frame
```
And lastly, we can use the for loop from the previous example, but incorporate a new line with the `rbind()` function to fill our data frame 'df.new' during each iteration of the loop
```R
color = c("red","blue","green") #an array that specifies the order of the colors we want to loop

for(i in color){   # initiate for loop

db = subset(df,df[,1]==i) #subset of df for rows that belong to color[i]

avg.value1 = mean(db[,2]) #mean of value1 column for db
avg.value2 = mean(db[,3]) #mean of value2 column for db

df.new = rbind(df.new,c(avg.value1,avg.value2))} #each iteration of the loop binds the recently calculated avg.value1 and avg.value2 to the version of df.new from the previous iteration of the loop

df.new = data.frame(color,df.new) #once the loop is finished we can combine our color sequence with the data frame 'df.new'

head(df.new) #values should be the same as the previous "nested loops" example.
```
