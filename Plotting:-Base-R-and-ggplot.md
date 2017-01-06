For the exercises in this module, we will use the `iris` dataset, which comes with your base R installation.

# reshape Package

"Long" and "wide" format.

> Exercise 1:

> Take a look at the `iris` dataset.  What format is it in?

### `cast()`

### `melt()`

---
# ggplot2 Package

ggplot2 is an R package capable of generating customizable publication-quality graphics.

## The grammar of graphics

ggplot works like a language, but instead of words you, string together different layers to build your plot. Just like any language ggplot has a grammar to make it interpretable. 


![](https://github.com/ibgradR/Rworkshop_2017/blob/master/ggplot_1.jpeg)



![](https://github.com/ibgradR/Rworkshop_2017/blob/master/ggplot2.jpeg)
### Data

* Must be a data frame

  * ggplot not concerned with data wrangling
  * data should be in "long" format i.e. graphics are defined by rows not columns
  * Can still index and create subsets of data using base R commands

### Building a plot

Once you have created your data frame, building a plot with ggplot involves defining and assembling different layers together using the plus sign. Below you can see some ggplot code to make a plot using iris data set. The basic grammar of a ggplot involves selecting:
 * **Data** and a set of **aesthetic** mappings that define how these data will be visualized
 * Geometric objects, **geoms**, are the objects you actually see on the plot: lines, points, bars, etc.
 * **Scales** link the data and the selected aesthetics making through legends and axes making the plot interpretable.


In the code below you can see how the aesthetics, geom, and scales layers are combined.
 * `ggplot()` is the base function in which we define all the data and variables. Anything defined in here will be global and apply to all layers.
 * Aesthetics: the `aes()` command inside `ggplot()` defines the x and y variables and specifies that each iris species is to be plotted as a separate color 
 * Geometric objects: `geom_point` creates a scatter plot
 * Scales for the plot: `scale_color_manual` creates a title for the legend and defines the colors for each iris species.


```R
ggplot(data= iris, aes(x= Sepal.Length, y= Sepal.Width, color= Species)) + 
  geom_point() + 
  scale_color_manual(name= "Iris Species", values= c("black", "red", "blue"))

```

---
We will now elaborate on the process of building ggplots


### Aesthetics and Geoms

There are different geometric objects and aesthetics that can be plotted using ggplot
 * Geoms: geom_point, geom_line, geom_bar, geom_boxplot, etc. (see the full list at [http://docs.ggplot2.org/current/](http://docs.ggplot2.org/current/))
 * Aesthetics: size, shape, color, fill, axes
    * different aesthetic traits can be combined together within the `aes()` command and separated by a comma
    * the `aes()` command can be nested inside `ggplot()` for global changes or within the specific `geom_xxx()` layer, which assigns different aesthetics to different geoms.

```R
ggplot(data= ChickWeight, aes(x= Time, y= weight, color= Chick)) +
  geom_point() + 
  geom_line()

ggplot(data= ChickWeight, aes(x= Time, y= weight)) +
  geom_point(aes(color= Diet)) + 
  geom_line(aes(color= Chick))
```

 * Aesthetics can be **set** or **mapped**
  * mapping involves assigning a values of a particular variable from the dataset to a type of aesthetic. ggplot will then automatically plot each geom with the correct aesthetic attributes
  * setting means defining the aesthetics of a geom separate from any variables in the dataset. This is done inside the `geom_xxx` command, but omits any `aes()` command 

``` R
# Mapping
ggplot(data= ChickWeight, aes(x= Time, y= weight)) +
  geom_point(aes(color= Diet))

# Setting
ggplot(data= ChickWeight, aes(x= Time, y= weight)) +
  geom_point(color= Diet)
```
 * The axes of a plot can also be customized
  * ggplot will title the axes of a plot by the column names of the data frame
  * to create new titles use the `labs()` command

```R 
ggplot(data= iris, aes(x= Sepal.Length, y= Sepal.Width, color= Species)) + 
  geom_point() + 
  labs(x= "Sepal Length (cm)", y= "Sepal Width (cm)")
``` 
 * Aesthetics must be grouped correctly 
  * If there is more than one y value for a given x value, ggplot will needs to know which y values are grouped together. This is especially relevant for with `geom_line`.
  * Using the `group` command indicates which observations are connect to each other. This will usually be a column of categorical variables in the data frame
 
``` R
# Incorrect
ggplot(Oxboys, aes(x= age, y= height)) +
  geom_line()

# Correct
ggplot(Oxboys, aes(x= age, y= height, group= Subject)) +
  geom_line()
```


> Exercise 1: Generating basic plots

1. Generate a scatterplot of sepal width vs sepal height for the `iris` dataset.
2. Use the `iris` dataset to generate a boxplot of species vs. sepal height, then make each boxplot a separate color
3. Use the `ChickWeight` dataset to make a line graph with correct groupings
4. Use the `Orange` dataset to vary the color, size, and shape of the aesthetics and customize the axis titles 

### Assigning ggplot objects

Now that you have the basic understanding of how ggplot works, lets go over a workflow to help organize your plots.

A common basic structure for plot is to:

1. Specify the data and variables in the `ggplot()` function and assign that as an object in R
2. Then add layers (geoms, scales, etc.) to the ggplot object

```R
# First specify ggplot function
plot.1 <- ggplot(data= iris, aes(x= Sepal.Length, y= Petal.Length)

# Then add additional layers
plot.1 + geom_point(aes(color= Species)) + labs(x= "Sepal Length (cm)", y= "Petal Length (cm)")
```

Using this format allows you to easily create multiple plots without having to retype the data and variables each time
```R
plot.1 + geom_point(aes(color= Species))
or
plot.1 + geom_point(aes(shape= Species))
```

### Barplots and Histograms

Our previous plots focused on line and scatter plots, now we will turn to bar plots. 
`geom_bar()` and `geom_histogram()` are the two commands for bar plots in R, with `geom_histogram()` being a special case of `geom_bar`

```R
bar.1 <- ggplot(data= faithful, aes(x= waiting))

bar.1 + geom_bar()

# Use the stat command to turn a bar plot into a histogram
bar.1 + geom_bar(stat= "bin", binwidth= 5)

# the above is equivalent to
bar.1 + geom_histogram(binwidth= 5)

# Use `fill` instead of `color` to change colors
bar.1 + geom_bar(aes(fill= "blue"))
```




## Scales

Transforming aesthetics into values that are meaningful to the computer

Color and shape identifiers

Controls mapping from data to aesthetic objects

## Stats

Statistical transformations of the data

Coordinate system: Cartesian, polar, spherical, etc.

## Theme or `theme()`

## Faceting or `facet_wrap()` and `facet_grid()`

> Final Homework

> Recreate this plot:

> [    ]