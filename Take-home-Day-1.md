For practice tonight, start by playing with the dataset in quadrats.csv

Read it in.

Use the many functions we discussed to "check out" this dataframe.

* How many variables are in this dataframe?
* Are any of them factors?
* How many levels are in the factors?
* Are any of the variables numeric?
* What are their ranges?

Then, try to answer some questions:

1. What is the mean of the variable Plantago for all rows that have the `Rectangle` for the variable `QuadShape`?

2. What is the median value of the variable 'NoSpecies` for the five observations that have the largest values of `Plantago`? 

3. What is the sum of `Plantago` for all observations where `RandHap` is "Rand" and `QuadShape` is "Square"?


One operator that we did not discuss today is `%%`.  Use a help query to figure out what it does.  Google as widely as necessary.  The variable `Plantago` is a count of Plantago plants observed.  Use the operator `%%` to determine if the total number of Plantago plants observed in the data set is a multiple of 5.  Is it?


Finally, use a loop to walk through the `quadrats` dataset line by line and fill a vector.  For observations where `QuadShape` is "Square" the vector should receive that observation's value for `Plantago`. Otherwise, the vector should receive the value for `NoSpecies`.  What is the mean of this vector?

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
