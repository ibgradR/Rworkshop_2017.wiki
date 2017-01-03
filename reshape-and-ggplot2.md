For the exercises in this module, we will use the `iris` dataset, which comes with your base R installation.

# reshape Package

"Long" and "short" format.

> Exercise 1:

> Take a look at the `iris` dataset.  What format is it in?

### `cast()`

### `melt()`


# ggplot2 Package

ggplot2 is an R package capable of generating highly customizable, publication-quality graphics.

## The syntax of ggplot2

### Layers

### Data

`ggplot(data=iris)+geom_point()` vs `ggplot()+geom_point(data=iris)`

## Aesthetic mappings or `aes()`

ggplot2 references your data via columns.

`ggplot(data=iris,aes())+geom_point()` vs `ggplot(data=iris)+geom_point(aes())`

### Groupings

## Geometric objects or `geom_xxx()`

> Exercise ?: Generate a basic plot

> 1) Generate a scatterplot of sepal width vs sepal height for the `iris` dataset.
> 2) Add a trend-line to your plot.

## Theme or `theme()`

## Faceting or `facet_wrap()` and `facet_grid()`

> Final Homework

> Recreate this plot:

> [    ]