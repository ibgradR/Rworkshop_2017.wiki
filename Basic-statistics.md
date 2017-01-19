## Introduction
* We are going to doing the basics of statistics
* We won’t be going too deeply into the math but just the following
  * t-tests
  * Analysis of variance
  * Linear regression model
  * How to check the model assumptions
  * How to interpret / extract summary results of model
  * How and when to use bootstrapping
  * How to do ordination
    * How to create distance matrices
    * How to then plot them onto multivariate space

### Model variables
Variables are the things that you measure. There are two types of variables in any statistical model. The variable whose variation we are interested is what we call the **response** or **dependent variable** (usually denoted by _y_). The variable that we hope explain (or not explain) the variation in the response / dependent variable is called the **explanatory**  or **independent** variable (usually denoted with _x_)

The variables themselves can come in two main flavours.
* Continuous (e.g., height, growth rate etc)
* Discrete / categorical (e.g., gender, experimental treatment etc)

### Model types
In this class, we are going to concern ourselves with general linear models. They are so called because their underlying structure is essentially an equation of linear form (y = a + bx), and they assume errors are normally distributed. However, these are not the same as **generalized linear models** which are a broader class of models that can deal even with non-normal errors (e.g., Poisson, Binomial etc). It is easier to understand that general linear models are just a special subset of this larger class of models.

For this workshop, we will only be delving into the implementation of general linear models such as the classic t-test, analysis of variance (ANOVA), and linear regression.

### What model should I use?
* The type of model you use is needless to say, dependent on your question
  * Is there a difference between two means?
  * Is there a relationship between one variable and another?
* The type of model you use will also be dependent on the structure of your data

The following table is a simplified summary:

| Question | Model | Response variable (RV) | Explanatory variable (EV) |
| --- | --- | --- | --- |
| Are a categorical EV and categorical RV independent of each other? | chi-square test | Categorical (2 categories) | Categorical (2 categories)
| Do two categories have different means? | t-test | Continuous | Categorical (2 categories)
| Do more than two categories have different means? | Analysis of variance (ANOVA) | Continuous | Categorical (>2 categories)
| What is the relationship between RV and EV? | Linear regression | Continuous | At least 1 continuous RV
| What is the relationship between RV and EV across different categories? | Analysis of covariance | Continuous | At least 1 continuous and 1 categorical EV

## Chi-square test
Often our data will take the form of counts.  When both our explanatory and our response variables are categorical, those counts can be organized into tables called contingency tables.  For example, if we want to know if our male classmates are significantly more likely to wear glasses than our female classmates, we might organize our data in a 2x2 contingency table like this:

| --- | glasses | no glasses |
| --- | --- | --- |
| **male** | 50 | 50 
| **female** | 30 | 70

We could then perform a chi-square test to see if our two variables are independent of one another.  Our null hypothesis would be that our explanatory variable (sex) has no influence on our response variable (eyewear).  We could execute this test as follows:

    > eyewear <- matrix(c(50,30,50,70),nrow=2)
    > chisq.test(eyewear)

        Pearson's Chi-squared test with Yates' continuity correction

    data:  eyewear
    X-squared = 7.5208, df = 1, p-value = 0.006099

This function returns a chi-square value, degrees of freedom (in this test: df = (# rows - 1) x (# columns - 1)), and a p-value.  This p-value tells us that if the null hypothesis is true the probability of obtaining these frequencies is 0.006.

The same null hypothesis could be tested using a G-test or Fisher's exact test.  There are also methods to analyze contingency tables with >2 response or explanatory variable categories.

## T.test
Say we are concerned with whether there is a difference between two or more sample means. For example, one can measure the heights of students in Berkeley, and ask if there is a significant difference in heights between males and females. In this case, the response variable (height) would be continuous, while the explanatory variable (gender) would be categorical.

The null hypothesis (H0) would be that the means of two (or more) samples are the same (i.e., they are drawn from the same distribution).

Such a test is called a two-sample t-test and can be as follows:

    > males <- c(176, 179, 177, 175, 180, 172, 178, 177)
    > females <- c(175, 174, 178, 171, 172, 173, 175, 174)
    > t.test(males, females)
    
    	Welch Two Sample t-test
    
    data:  males and females
    t = 2.3684, df = 13.683, p-value = 0.03317
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     0.2542003 5.2457997
    sample estimates:
    mean of x mean of y 
       176.75    174.00 

We can see that the p-value is 0.033, suggesting that males and females have significantly different mean heights under a confidence level of 0.95. However, remember that p-values are meaningless without reference to the null hypothesis (that the means are the same). A more complete interpretation of this p-value is that the probability of obtaining such a difference in means, given the sample size, AND given ** the null hypothesis is true** is 0.033.

## Analysis of variance (ANOVA)
If you have more than two categories in your categorical variable, you will have to do an Analysis of Variance (ANOVA), which is a more general method for 2 or more “populations”.

Like the t-test, this model assumes equal variance across populations, normality in errors and independence in variance etc. But unlike the t-test (which uses the t-statistic), an ANOVA uses the F-statistic, which summarizes the degree to which the variance in a sample can be explained by having different categories (each with their own mean).

The null hypothesis when performing an ANOVA is that the means are equal. This also means that an ANOVA can only tell you whether means are statistically different from each other, but **not* which specific categories are significantly different from each other.

Let's first create a simulated dataset of three populations (each of 10 values) that have been randomly sampled from different normal distributions.

    > y <- c(rnorm(n = 10, mean = 3, ), rnorm(n = 10, mean = 0), rnorm(n = 10, mean = -3))
    > x <- rep(c("high", "med", "low"), each = 10)

When you run a statistical test in R, you create a model object which stores all the results. We can assign this model object to a variable so we can retrieve it later. To perform an ANOVA, we can either use the linear model function `lm()` or the anova model function `aov()`.

To specify the variable relationship, we use the `~` sign. y ~ x basically means that y is a function of x (i.e., y = f(x))

    > anova1 <- aov(y~x)

    > anova2 <- lm(y~x)

The underlying model structure is the same regardless of which function you use, but the way the results are presented is different. We can summarize the model results by using the `summary()` function on the model object.

    > summary(anova1)
                    Df Sum Sq Mean Sq F value   Pr(>F)    
    x            2 173.38   86.69   91.53 9.37e-13 ***
    Residuals   27  25.57    0.95                     
    ---
    Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Both model objects contain the same information, but here you can see that a linear model object is pre-programmed to give you a different set of information, rather than an anova model object.

    > summary(anova2)
    Call:
    lm(formula = y ~ x)
    
    Residuals:
        Min      1Q  Median      3Q     Max 
    -1.8525 -0.5998 -0.1558  0.7649  1.6237 
    
    Coefficients:
                Estimate Std. Error t value Pr(>|t|)    
    (Intercept)   3.0580     0.3077   9.937 1.63e-10 ***
    xlow         -5.8886     0.4352 -13.530 1.52e-13 ***
    xmed         -2.9714     0.4352  -6.827 2.47e-07 ***
    ---
    Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

    Residual standard error: 0.9732 on 27 degrees of freedom
    Multiple R-squared:  0.8715,	Adjusted R-squared:  0.862 
    F-statistic: 91.53 on 2 and 27 DF,  p-value: 9.365e-13

We can see from the first output that the means are significantly different from each other. The probability of obtaining an F-statistic as high as the one calculated in our data, given the sample size, and given the null hypothesis were true, is 1.63e-10 (an incredibly small number).

From the second output, we can also see that the estimated means in the summary output. Under our simulation, we should expect means (-3, 0, 3) from three categories (high, med, low) respectively. But here, we see that the means are now relative to each other. The reason is that R automatically returns the intercept term as the first alphabetical category (in this case "high"), and all other coefficients will be relative to that (the mean for the "med" category will be 3.0588  -2.97).

## Exercise 1: ANOVA Practice
Using the iris dataset, answer the following questions:
(Hint: to load the iris dataset, type `> data(iris)`. You will have to inspect the dataset before applying your model.)

1. Do species of iris statistically significantly differ in their petal length? 

2. By only interpreting the model object, what are the estimated mean petal lengths for each species?

3. What is the F-statistic and p-value?

## Linear regression
Linear regressions are useful if you are looking for a linear relationship between two continuous variables. Here, we outline the steps (from fitting a model to evaluating it) and how to do it in R.

### Step 1: Visualize your data

Before you fit a model, one should visualize the data that you would like to analyze (this is to get a first impression of the structure of your data). The Anscombe's quartet below is a perfect example of why this is important.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/0/06/Anscombe's_quartet_2.svg/789px-Anscombe's_quartet_2.svg.png)

All 4 plots have the exact same correlation coefficient, variance in x, variance in y, mean in x, mean in y, and best fit linear regression relationship. If there are any clear non-linearities in your relationship, you should reconsider the use of a linear model.

Let's create some simulated data where we know the relationship and introduce some normally distributed error so it looks nice and realistic. This should mimic a y = x linear relationship with a slope of 1 and an intercept of 0.

    > x <- 1:20 + rnorm(n = 20, mean = 0, sd = 1)
    > y <- 1:20 + rnorm(n = 20, mean = 0, sd = 1)
    > yourdata <- data.frame(y, x) # Create a dataframe with x and y as columns
    > plot(y~x, data = yourdata)

![](https://github.com/ibgradR/Rworkshop_2017/blob/master/docs/source/stats/linearRegressionSim.jpeg)

### Step 2: Fitting the model to your data

To fit a one variable model, the syntax is simple and is the same as the ANOVA example (above), except this time your explanatory variable is continuous. 

If you have a data frame, you can specify the columns in the data frame that you would like to use.

    > mod1 <- lm(yourdata$y ~ yourdata$x)

But if you specify a "data" argument, things are much simpler and clearer

    > mod2 <- lm(y ~ x, data = yourdata)

This will fit a linear regression model of the form y = a + b<sub>1</sub>x + e, where a is the intercept, b<sub>1</sub> is the slope of the relationship, e is the error

### Step 3: Checking if your model is adequate

Linear models assume constant variance (i.e., no heteroscedasticity) and that the residuals (error) is normally distributed. We can check for that

Using the base R plotting function hist(), we can get a histogram of the residuals

    > hist(residuals(mod1))

![](https://github.com/ibgradR/Rworkshop_2017/blob/master/docs/source/stats/linearRegressionResid.jpeg)

One can use the associated plot method for the model object. This produces four different plots. They basically show if there is any violation of constant variance, or excessively influential observations that may be skewing the model (typically outliers or extreme data points, but not always).

    > par(mfrow = c(2,2)) # Create a panel with 2 rows and 2 columns
    > plot(mod1)

![](https://github.com/ibgradR/Rworkshop_2017/blob/master/docs/source/stats/linearRegressionDiagnostic.jpeg)

### Step 4: Reading the summary output

Once you are happy that your model adequately fits your data, you can then get a detailed overview of the model using `summary()`

    > summary(mod1)

    Call:
    lm(formula = y ~ x)

    Residuals:
        Min      1Q  Median      3Q     Max 
    -2.8730 -0.6536 -0.2612  0.7951  2.7013 

    Coefficients:
                Estimate Std. Error t value Pr(>|t|)    
    (Intercept)  0.34135    0.49229   0.693    0.494    
    x            0.96076    0.02727  35.231   <2e-16 ***
    ---
    Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

    Residual standard error: 1.332 on 28 degrees of freedom
    Multiple R-squared:  0.9779,	Adjusted R-squared:  0.9772 
    F-statistic:  1241 on 1 and 28 DF,  p-value: < 2.2e-16

The `(Intercept)` coefficient provides the best-fit intercept for our simulated data (which is close to 0), whereas the `x` coefficient provides the best-fit slope for our simulated data (which is close to 1).

The `summary` print out also provides the significance for the relationship (p <2.2e-16), test statistics (F-statistic), two types of R-squared, and various other measures of variance.

## Exercise 2: Linear regression
Using the iris dataset, perform a linear regression of `Petal.Length` and `Sepal.Width`

1. Plot `Petal.Length` against `Sepal.Width` (bonus: do it in ggplot, and colour each species a different colour)

2. Perform model diagnostics on this linear regression. Are any model assumptions violated?

3. Is there a significant linear relationship between `Petal.Length` and `Sepal.Width`?

4. What is the R-squared value, slope and intercept of this linear regression? 

## Multiple regression
Sometimes, we might be interested in the influence of more than 1 explanatory variable or interactions between explanatory variables on the response variable.

### Additive effects
To include multiple continuous explanatory variables to your model, we can use the `+` notation when specifying our model.

For example, if you would like to fit a model where explanatory variables `x` and `z` both influence the response variable `y`:
    > mod1 <- lm(y ~ x + z)

This effectively fits a model of the form y = a + beta<sub>1</sub>x + beta<sub>2</sub>z + e. The output is now slightly more complicated, and will now include the estimated slope for the relationship of y against z

Let's try this with some data.

    > data(iris)
    > mod1 <- lm(Sepal.Length ~ Sepal.Width + Petal.Length, data = iris)
    > summary(mod1)
    Call:
    lm(formula = Sepal.Length ~ Sepal.Width + Petal.Length, data = iris)

    Residuals:
         Min       1Q   Median       3Q      Max 
    -0.96159 -0.23489  0.00077  0.21453  0.78557 

    Coefficients:
                 Estimate Std. Error t value Pr(>|t|)    
    (Intercept)   2.24914    0.24797    9.07 7.04e-16 ***
    Sepal.Width   0.59552    0.06933    8.59 1.16e-14 ***
    Petal.Length  0.47192    0.01712   27.57  < 2e-16 ***
    ---
    Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

    Residual standard error: 0.3333 on 147 degrees of freedom
    Multiple R-squared:  0.8402,	Adjusted R-squared:  0.838 
    F-statistic: 386.4 on 2 and 147 DF,  p-value: < 2.2e-16

In this case, the model in its entirety appears quite significant, and the individual slopes for each variable appear significant. However, before you publish this Nature paper, make sure you also check that the model is an adequate one (see Step 3 above).

### Interactions
We use the `*` of `:` notation to specify interactions between two variables. However, the `*` notation also fits the additive effects of variables themselves. For example, the two model specifications below are IDENTICAL.

```R
    > mod1 <- lm(y ~ x*z)
    > mod2 <- lm(y ~ x + z + x:z)
```
This fits a model of the form y = a + beta<sub>1</sub>x + beta<sub>2</sub>z + beta<sub>3</sub>xz + e

## Exercise 3: Interaction terms
Using the iris dataset, perform a linear regression of `Petal.Length` against `Sepal.Width`, `Sepal.Length` and an interaction between `Sepal.Width` and `Sepal.Length`

1. Perform model diagnostics on this linear regression model. Are any model assumptions violated?

2. Is the interaction term significant?


## Analysis of covariance (ANCOVA)
An analysis of covariance is a combination of both an ANOVA and a linear regression. It is used when you want a model with a continuous response variable, and continuous AND categorical explanatory variables.

For example, let's suppose we would like to know the relationship between Sepal.Width and Sepal.Length among iris flowers. However, one may hypothesize that this relationship might vary depending the three species sampled!

The simplest model (top left) would be to assume all three species share the same slope and intercept. In this case, a simple one-variable linear regression of Sepal.Width and Sepal.Length would suffice. This is not an ANCOVA as it doesn't have a categorical explanatory variable.

```R
> data(iris) # Load the iris dataset
> notancova <- lm(Sepal.Width ~ Sepal.Length)
```

However, one can also fit models that relax those assumptions, like allowing the three species to have different intercepts but the same slope (top right), or different slopes but the same intercept (bottom left), or even different intercepts and slopes the three species (bottom right; the most sophisticated model).
![](https://github.com/ibgradR/Rworkshop_2017/blob/master/docs/source/stats/ancova.jpeg)

To fit a model where there are species-specific intercepts but the same slope. One just has to specify an additive effect of `Species`.

### ANCOVA model 1: Different intercepts, same slope
```R
> ancova1 <- lm(Sepal.Width ~ Sepal.Length + species, data = iris)
> summary(ancova1)

Call:
lm(formula = Sepal.Width ~ Sepal.Length + Species, data = iris)

Residuals:
     Min       1Q   Median       3Q      Max 
-0.95096 -0.16522  0.00171  0.18416  0.72918 

Coefficients:
                  Estimate Std. Error t value Pr(>|t|)    
(Intercept)        1.67650    0.23536   7.123 4.46e-11 ***
Sepal.Length       0.34988    0.04630   7.557 4.19e-12 ***
Speciesversicolor -0.98339    0.07207 -13.644  < 2e-16 ***
Speciesvirginica  -1.00751    0.09331 -10.798  < 2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 0.289 on 146 degrees of freedom
Multiple R-squared:  0.5693,	Adjusted R-squared:  0.5604 
F-statistic: 64.32 on 3 and 146 DF,  p-value: < 2.2e-16
```
Let's try to break down the coefficient estimates.
* The `(Intercept)` coefficient gives the intercept for the species setosa (this is the default because `setosa` is the first category / factor level alphabetically).
* The `Sepal.Length` coefficient gives the estimated slope for all three species.
* The `Speciesversicolor` gives the **difference** in intercept for the species versicolor (i.e., relative to the `(Intercept)` term)
* The `Speciesvirginica` gives the **difference** in intercept for the species virginica (i.e., relative to the `(Intercept)` term)

### ANCOVA model 2: Different slopes, same intercept
To fit a model where there are species-specific slopes but not intercepts, we can use the interaction syntax `:`. One way to remember how this works is that there is an **interaction** between the relationship of `Sepal.Width` and `Sepal.Length` with `Species` 

```R
> ancova2 <- lm(Sepal.Width ~ Sepal.Length + Sepal.Length:Species)
> summary(ancova2)

Call:
lm(formula = Sepal.Width ~ Sepal.Length + Sepal.Length:Species, 
    data = iris)

Residuals:
     Min       1Q   Median       3Q      Max 
-0.86711 -0.15751  0.00376  0.17614  0.60926 

Coefficients:
                               Estimate Std. Error t value Pr(>|t|)    
(Intercept)                     0.78852    0.27026   2.918  0.00408 ** 
Sepal.Length                    0.52857    0.05430   9.735  < 2e-16 ***
Sepal.Length:Speciesversicolor -0.19487    0.01335 -14.602  < 2e-16 ***
Sepal.Length:Speciesvirginica  -0.19774    0.01637 -12.080  < 2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 0.2785 on 146 degrees of freedom
Multiple R-squared:    0.6,	Adjusted R-squared:  0.5917 
F-statistic: 72.99 on 3 and 146 DF,  p-value: < 2.2e-16
```
Unlike the first model
* The `(Intercept)` coefficient gives the intercept for all three species.
* The `Sepal.Length` coefficient now gives the estimated slope for the species setosa (again, this is the default because `setosa` the first category / factor level alphabetically).
* The `Sepal.Length:Speciesversicolor` gives the **difference** in slope for the species versicolor (i.e., relative to the `Sepal.Length` term)
* The `Sepal.Length:Speciesvirginica` gives the **difference** in intercept for the species virginica (i.e., relative to the `Sepal.Length` term)

### ANCOVA model 3: Different slopes, different intercepts
Now, time for the big finale. If we think that the relationship between Sepal.Width and Sepal.Length are going to vary in both slope and intercept across species, we can just include all the terms that were included before.

```R
> ancova3.1 <- lm(Sepal.Width ~ Sepal.Length + Species + Sepal.Length:Species, data = iris)
> ancova3.2 <- lm(Sepal.Width ~ Sepal.Length * species, data = iris)
```

## Exercise 3: ANCOVA Practice
Analyze the final model `ancova3.1`:

1. What are the slopes and intercepts for each species for the relationship between `Sepal.Width` and `Sepal.Length`?

2. Which terms are significant?

## Extracting values from a model object
You may need to extract values from a model object. Model objects are essentially lists, and so we can peer into their internal workings using the `str` function

```R
str(ancova3.1)
```

One can also control how deep the `str` goes. For example, if I am only interested in the first nested layer, I can use the `max.level` argument

```R
str(ancova3.1, max.level = 1)
```

Notice how each of the individual components of the model object have a `$` index? We can use this to pull out certain parts of the model object

```R
ancova3.1$coefficients
ancova3.1$residuals
```

## Model selection

So if I have multiple models, how do I decide which model is best? There is a lot of literature on this! I personally “grew up” on stepwise deletion of terms from a maximal model (which includes all explanatory variables and their interactions) informed by AIC or likelihood ratio tests, whereas others might have learnt a model building protocol that includes the stepwise addition of terms. Others swear by a model averaging approach which averages across a set of candidate models that have varying combinations of variables.

**I don’t believe there is an empirically-derived best answer.**

But as long as you have explored your data, tested that the model is adequate (i.e., it’s not a bad model, and the model assumptions are not violated) and its performance against other candidates, I think you’ll be fine.


## Bootstrapping
###Disclaimer
There are **two applications of bootstrapping** - to fill ‘missing’ data, and to undertake statistical comparison. 
They use the same concept, but different applications. Seeing ‘bootstrapping’ in a paper doesn’t necessarily mean stats.
Here, we are going to demonstrate the bootstrapping concept in its application to statistics.

###Context
For the statistical tests we have covered to far we make assumptions about the true distribution our data sample represents.

For example, let's look at the 'iris' data set we introduced earlier, and compare the sepal lengths of the three species using box-plots.
```R
data("iris")

boxplot(iris$Sepal.Length ~ iris$Species, 
        ylab='Sepal Length', xlab='Species', 
        main='Iris sepal length by species')
```
Showing you the following
![](https://github.com/ibgradR/Rworkshop_2017/blob/master/docs/Bootstrapping/Iris Boxplots1.png)

If we were to test for differences between these sampled species using our parametric approaches above, we are making assumptions about our data. We check some of these assumptions above.

Our samples are taken from distributions of real values which describe each population (species). In this case, we might expect the sepal lengths for each of our three species to be normally distributed around a mean. Our statistics are all about saying whether or not we think these distributions (one for each species) have different means.

One core assumption here is that **even if the means of each distribution are different, the generic shape of those distributions is the same**. 

This remains true whether we are using tests assuming a normal, binomial, poisson distribution etc. The underlying assumption is that the generic shape of the distribution is the same for each population.

We can visualise this in the Iris data set.

Let's add the data points to our box plot using the follow line:
```R
stripchart(iris$Sepal.Length ~ iris$Species, 
           vertical = TRUE, method = "jitter", jitter=0.02, 
           add = TRUE, pch = 20, col = 'red1')
```
Which should show the following
![](https://github.com/ibgradR/Rworkshop_2017/blob/master/docs/Bootstrapping/Iris Boxplots2.png)

Adding the sample data points makes it a little easier to relate boxplots to histograms. We can plot three histograms with distributions drawn over them describing the same data points
```R
## Don't worry too much about the content of this code - we're running it to illustrate a point using the graphs
## as examples. We've taught you ggplot2 instead, so don't worry about understanding this! Feel free to run it directly
## into the console rather than keeping it in your script.
par(mfrow=c(3,1))

SL1 <- iris$Sepal.Length[which(iris$Species=='setosa')]

h1 <- hist(SL1, xlab='Sepal Length', main='Distribution for species: setosa')
xfit<-seq(min(SL1),max(SL1),length=40) 
yfit<-dnorm(xfit,mean=mean(SL1),sd=sd(SL1)) 
yfit <- yfit*diff(h1$mids[1:2])*length(SL1) 
lines(xfit, yfit, col="black", lwd=2)

SL2 <- iris$Sepal.Length[which(iris$Species=='versicolor')]

h2 <- hist(SL2, xlab='Sepal Length', main='Distribution for species: versicolor')
xfit<-seq(min(SL2),max(SL2),length=40) 
yfit<-dnorm(xfit,mean=mean(SL2),sd=sd(SL2)) 
yfit <- yfit*diff(h2$mids[1:2])*length(SL2) 
lines(xfit, yfit, col="black", lwd=2)

SL3 <- iris$Sepal.Length[which(iris$Species=='virginica')]

h3 <- hist(SL3, xlab='Sepal Length', main='Distribution for species: virginica')
xfit<-seq(min(SL3),max(SL3),length=40) 
yfit<-dnorm(xfit,mean=mean(SL3),sd=sd(SL3)) 
yfit <- yfit*diff(h3$mids[1:2])*length(SL3) 
lines(xfit, yfit, col="black", lwd=2)

par(mfrow=c(1,1))

```
Showing the following three-panel graph
![](https://github.com/ibgradR/Rworkshop_2017/blob/master/docs/Bootstrapping/Iris Histograms.png)


In this case, our distributions are all of the same generic shape. Great! Specifically, they all also have similar variance, and given the similarity of the distributions, are likely to have similar distributions of errors.

But what happens when populations have notably different shaped distributions? For example, very different variances?
This is one of the applications of bootstrapping in place of parametric statistics, and will be the scenario underpinning the following example.

###Concept

Let's say we have sampled some populations. Each sample is fairly large, and there is a lot of overlap in our data. We want to say if the mean values of these populations differ.

Rather than assuming our populations have similar variances, or similar distributions of errors, we can instead create likelihood distributions for the mean of each population.

**We construct a distribution which describes the likelihood of the mean value for each population**

We do this by **sampling our sample** (with replacement), to create 1000s of iterations of that sample, which capture the variation of the data. From these 1000s of samples, we calculate a mean from each one. These 1000s of means (10,000 is a common standard, but feel free to go higher) represent the likelihood distribution of the true mean of the population.

The constructed distributions may differ considerably, or may appear quite similar. **Crucially, we make no assumptions about their shape**

We can then compare these constructed distributions to decide if two or more populations differ, by specifying a maximum threshold of overlap. Commonly, we may specify that for two distributions the maximum threshold of overlap is the top 2.5% of one distribution with the bottom 2.5% of the other, corresponding to  p < 0.05
**Altering this threshold is the conceptual equivalent of specifying different p-value thresholds for significance in classical statistics**

### Exercise 4: Executing this in R

We're going to introduce a dataset with samples from two populations.
Each population has had 80 individuals sampled for some quantitative trait.
We want to know if the means for this trait differ between the two populations.

**From now on, we're hoping you can produce outputs without example code - so have a go at applying what you have learned so far**

Load the [dataset](https://github.com/ibgradR/Rworkshop_2017/blob/master/Bootstrapping%20Exercise%20Data.RData) and check it as you expect from the above description. The data is uninformatively called 'Data'.
(Try the ``` head() ``` and ```str()``` functions here).

Let's start by trying a quick t-test to see if our quantitative trait differs across populations.

You should get the following output:
```R
	Welch Two Sample t-test

data:  Data$Population1 and Data$Population2
t = -1.938, df = 60.392, p-value = 0.0573
alternative hypothesis: true difference in means is not equal to 0
95 percent confidence interval:
 -16.6946493   0.2628418
sample estimates:
mean of x mean of y 
 32.93483  41.15073 
```

Our p-value is above the typically accepted significance threshold, yet our means look starkly different and our sample sizes are reasonable. This seems a bit odd.

Let's compare the samples with boxplots:
![](https://github.com/ibgradR/Rworkshop_2017/blob/master/docs/Bootstrapping/RawData Boxplots.png)


We can see that the samples have very different variances.

Let's also have a look at the histograms of the two samples.

Population 1 looks as we might expect, but Population 2 shows a very different distribution:
![](https://github.com/ibgradR/Rworkshop_2017/blob/master/docs/Bootstrapping/RawData Histograms.png)


We're going to put to use our bootstrapping approach to get around the obvious problems this data presents.


**Try and use the knowledge you have acquired over this course to follow these steps**

1. Create either two vectors, a 2-column matrix or data frame, with 50,000 rows to store the means which will make up your distributions

2. Use a for() loop to fill these columns with your 50,000 means for each of the 2 samples.
 * Each mean will be taken from a new sample the same size as the original (80 measurements)
 * Try looking up the ``` sample() ``` function for help with this

3. Plot a histogram of each constructed distribution

4. Calculate the lower and upper limits which tell us whether or not our distributions overlap
 * Use the equivalent to a p <0.05, two-tailed test.
 * the ``` quantile() ``` function should be used.

5. What can we say about whether the mean value for this trait is different between the two populations?

###Caveats
Bootstrapping is powerful, and many scientists have embraced it with a fervor which treats bootstrapping as a statistical panacea. 

We would like to reiterate that while bootstrapping seems like an easy way to avoid worrying about many of the assumptions classical statistics makes, it relies heavily what calculation your distribution is made from (mean, median, intercept, beta values from a linear model etc). Additionally, it requires thorough sampling to genuinely approximate the real population distributions. **Small samples sizes should strongly discourage you from considering this approach**

**If your data sets don’t overlap originally, don’t even think about bootstrapping.**
(If you can't think why we say this, ask!)


The commented solution code for this example is now below:

```R

## Here we load the data downloadable from the wiki using the 'file.choose()' function, which opens a sandard operating-system style
## document window
##'.RData' files are entire R environments which can be saved - think of them as 'pick up where you left off'.
load(file.choose())

## We (foolishly) assume that measuring a quantitative trait in two comparable populations, with the same sample size (60), allows us to jump in and do a t-test
t.test(Data$Population1, Data$Population2, alternative="two.sided", paired=F)

##There is a big difference between the means, and good degrees of freedom, but the p-value is quite high given those two things - why?

## Plot a boxplot of the two population to check what's going on
boxplot(Data, ylab='Trait')

## We can see population 2 has much higher variance than population 1. This is a real problem as it violates some of the assumptions
## we make when undertakinga  t-test

## Here we use histograms to look at the two samples in more detail
## we use the 'par(mfrow=c(x,y)) to arrange the graphs in a grid of x rows and y columns (in this case, 1 row 2 columns, so side-by-side)
par(mfrow=c(1,2))
hist(Data$Population1)
hist(Data$Population2)
par(mfrow=c(1,1))

## We can see that whilst the distribution of population 1 looks as we expect, population 2 is an atypical distribution.

## We have fairly thorough sampling and are trying to compare the means of two very different distributions - this is a good
## candidate for boostrapping



## We decide on using a bootsrap replication of 50,000, which the kind of order of magnitude gnerally accepted
## This means we'll be gatheringa  total of 100,000 mean values - 50,000 for each population
## We create a data frane to store these means in
## Here I do that by creating a matrix full of NA values, with 50,000 rows and 2 columns
## I coerce that into a dataframe and call it 'BootData' all in one line
## I then name the columns in 'BootData' as 'Population1' and 'Population2'
BootData <- as.data.frame(matrix(NA, ncol=2, nrow=50000))
colnames(BootData) <- c('Population1','Population2')

## We now need to calculate our 50,000 means for each population.
## We do this using a for() loop
## We set the loop to run over the values 1 to 50,000; storing the value as 'x' each time
for(x in 1:50000){
  
  ## We select a cell in our 'BootData' dataframe. In this case, we use the xth row
  ## meaning the 1st for loop run, where x=1, will first the first row, and the last
  ## for loop run, where x= 50,000, will fill the last row
  ## We replace the NA values in BootData with a mean. That mean is taken from a sample of the
  ## original data, where we sample the original data 60 times with replacement
  ## we use 'size=60' because that is our original sample size
  
  ## This line fills the xth row in the 'Population1' column of 'BootData', and samples form the 'Population1' column of our original data
  BootData$Population1[x] <- mean(sample(Data$Population1, size=60, replace=TRUE))
  ## This does the same for 'Population2'
  BootData$Population2[x] <- mean(sample(Data$Population2, size=60, replace=TRUE))
  
}

## You now might want to check what the 'BootData' dataframe looks like.
## Try either head(BootData) or View(BootData)
## A good thing to check for here is that all the values are NOT the same.
## If you missed out the [x] row subsets above, each column would have only the very final mean value calculated for it filling the whole column

## If you want to check that all the NA values have been replaced, we use the following line:
sum(is.na(BootData))
## This returns a TRUE or FALSE value for every element (cell) in the 'BootData' dataframe. R treats TRUE and == 1 and FALSE as == 0, so the number the sum()
## function spits out is how many NAs are in the dataframe.
## If it spits out a 0, we know our original 100,000 NA values have all been replaced with means


## If all of the above looks promising, the final good check to do it a distribution of two mean likelihood distributions we have approximated
## We can use histograms fo this
hist(BootData$Population1)
hist(BootData$Population2)


## These look much more pleasant! The final task is taking the lower and upper limits from these likelihood distributions
## which we compare to see if they overlap
## For this we use the quantile() function. Have a look at the help file to try and understand this function
## (In essence, it calulates the value for which that proportion of the sample is under and over)

## In this case, we want the limiits correponding to the bottom 2.5% and top 97.5% of each distribution
## This corresponds to a significance threhold of p < 0.05. These values are our confidence interval bounds.
## If that doesn't seem super clear, revise the details of how a t-test works
## It should hopefully clear up what the quantile function is doing
## (The difference is we have made our own distributions for the uncertainity attached to our mean values, rather than use a t distribution)
Pop1 <- quantile(BootData$Population1, c(0.025,0.975))
Pop2 <- quantile(BootData$Population2, c(0.025,0.975))

## Type 'Pop1' and 'Pop2' into the console to see the lower and upper limits for the 95% confidence intervals of each distributions.
## We can see that the upper limit of Pop1 and lower limit of Pop2 overlap, showing that we cannot reject our null hypothesis
## and cannot say that the mean values for this trait are different between Population1 and Population2


```




##Summary
Open the floor to questions / other analyses people are interested in

http://www.ats.ucla.edu/stat/mult_pkg/whatstat/



***
