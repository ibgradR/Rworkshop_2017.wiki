For the exercises in this module, we will use the `iris` dataset, which comes with your base R installation.

# reshape Package

"Long" and "wide" format.

> Exercise 1:

> Take a look at the `iris` dataset.  What format is it in?

### `cast()`

### `melt()`


# ggplot2 Package

ggplot2 is an R package capable of generating highly customizable, publication-quality graphics.

## The syntax of ggplot2

### "The grammar of graphics"

### Layers

Data and aesthetic mapping, statistical transformation, geometric object, position adjustment

### Data

* Must be a data frame

  * ggplot not concerned with data wrangling
  * data should be in "long" format i.e. graphics are defined by rows not columns
  * Can still index and create subsets of data using base R commands

### Building a plot

Once you have created your data frame, building a plot with ggplot involves defining and assembling different layers together using the plus sign. Below you can see some ggplot code to make a plot using iris data set. The basic grammar of a ggplot involves selecting:
 * **Data** and a set of **aesthetic** mappings that define how these data will be visualized
 * Geometric objects, **geoms**, are the objects you actually see on the plot: lines, points, bars, etc.
 * **Scales** which link the data and the selected aesthetics making through legends and axes, which make the plot interpretable.



 * Aesthetics: the `aes()` command inside ggplot() indicating what the x and y variables will be
 * Geometric objects: `geom_point` creates a scatter plot
 * Scales for the plot: 'scale_color_manual' 

```R
ggplot(data= iris, aes(x= Sepal.Length, y= Sepal.Width)) + 
  geom_point(aes(color= Species)) + 
  scale_color_manual(name= "Iris Species", values= c("black", "red", "blue"))

```


ggplot 
`ggplot(data=iris)+geom_point()` vs `ggplot()+geom_point(data=iris)`



## Aesthetics

* Aesthetics define what data will be plotted and the aesthetic qualities of these data
  * Size, shape, color, etc.


`ggplot(data=iris,aes())+geom_point()` vs `ggplot(data=iris)+geom_point(aes())`

### Groupings

## Geometric objects or `geom_xxx()`

The type of geometric shape that is plotted

Bar, line, scatterplot, etc.

> Exercise ?: Generate a basic plot

> 1) Generate a scatterplot of sepal width vs sepal height for the `iris` dataset.
> 2) Add a trend-line to your plot.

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