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

Must be a data frame

ggplot not concerned with data wrangling

Can still index and create subsets of data using base R commands

Graphics defined by rows not columns

`ggplot(data=iris)+geom_point()` vs `ggplot()+geom_point(data=iris)`

## Aesthetic mappings or `aes()`

What data will be plotted and how the aesthetics will look

Size, shape, color of geometric objects

Axes

Shapes

Colors

Sizes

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