For practice tonight, start by playing with the dataset in quadrats.csv

Read it in.

Use the many functions we discussed to "check out" this dataframe.

    * How many variables are in this dataframe?
    * Are any of them factors?
    * How many levels are in the factors?
    * Are any of the variables numeric?
    * What are their ranges?


<details>
  <summary>**SOLUTIONS**</summary><p>
```R

# How many variables are in this dataframe?
    # 8!
> quadrats <- read.csv("quadrats.csv")
> head(quadrats)
> str(quadrats)


# Are any of them factors?
    # yes, RandHap and QuadShape


# How many levels are in the factors?

> levels(quadrats$RandHap)
    # 2

> levels(quadrats$QuadShape)
    # 3


# Are any of the variables numeric?
    # yes, Transect, QuadSize, Location, Taraxia, Plantago, and NoSpecies are all numeric


# What are their ranges?

> range(quadrats$Transect)
    # 1 to 2

> range(quadrats$QuadSize)
    # 0.25 to 0.50

> range(quadrats$Location)
    # 0 to 50

> range(quadrats$Plantago)
    # 0 to 30

> range(quadrats$Taraxia)
    # 0 to 8

> range(quadrats$NoSpecies)
    # 3 to 13
```
</p></details>





Then, try to answer some questions:

1. What is the mean of the variable Plantago for all rows that have the `Rectangle` for the variable `QuadShape`?

<details>
  <summary>**SOLUTION**</summary><p>
```R
rect <- quadrats[quadrats$QuadShape=="Rectangle",]
mean(rect$Plantago)
```
</p></details>

2. What is the median value of the variable 'NoSpecies` for the five observations that have the largest values of `Plantago`? 

<details>
  <summary>**SOLUTION**</summary><p>
```R
sort.plantago <- quadrats[rev(order(quadrats$Plantago)),]
median(sort.plantago$NoSpecies[1:5])
```
</p></details>

3. What is the sum of `Plantago` for all observations where `RandHap` is "Rand" and `QuadShape` is "Square"?

<details>
  <summary>**SOLUTION**</summary><p>
```R
RandSquare <- subset(quadrats, quadrats$RandHap=="Rand" & quadrats$QuadShape=="Square")
sum(RandSquare$Plantago)
```
</p></details>



One operator that we did not discuss today is `%%`.  Use a help query to figure out what it does.  Google as widely as necessary.  The variable `Plantago` is a count of Plantago plants observed.  Use the operator `%%` to determine if the total number of Plantago plants observed in the data set is a multiple of 5.  Is it?

<details>
  <summary>**SOLUTION**</summary><p>
```R
help("%%")
    # It's the modulus operator!

sum(quadrats$Plantago) %% 5
    # Nope, not a multiple of 5!  It leaves a remainder of 1!
```
</p></details>


Finally, use a loop to walk through the `quadrats` dataset line by line and fill a vector.  For observations where `QuadShape` is "Square" the vector should receive that observation's value for `Plantago`. Otherwise, the vector should receive the value for `NoSpecies`.  What is the mean of this vector?

<details>
  <summary>**SOLUTION**</summary><p>
```R
hwthing <- rep(0,length(quadrats$RandHap))

for (rownumber in 1:nrow(quadrats)){
  if(quadrats[rownumber,3]=="Square") {hwthing[rownumber] <- quadrats[rownumber,6]}
      else 
        {hwthing[rownumber] <- quadrats[rownumber,8]}
    
   }

hwthing
```
</p></details>



### Chained if... else... statements

What do you expect the following code to return if `x` equals 2?  If `x` equals 10?  If `x` equals 30?

```R
if (x < 14) {
   print("Less than 14")
} else if (x < 7){
   print("Less than 7")
} else {
   print("More than 14")
}
```
