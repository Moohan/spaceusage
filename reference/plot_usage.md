# Plot usage data

Creates a plot of the data provided by
[`get_usage()`](https://moohan.github.io/spaceusage/reference/get_usage.md).

## Usage

``` r
plot_usage(usage_data, plot_title = NULL, by = c("user", "folder", "both"))
```

## Arguments

- usage_data:

  data provided by
  [`get_usage()`](https://moohan.github.io/spaceusage/reference/get_usage.md)

- plot_title:

  The title to use for the plot, by default it will try to guess the
  drive name and use that.

- by:

  one of "user" (default), "folder" or "all" to split the plot by

## Value

a [ggplot](https://ggplot2.tidyverse.org/reference/ggplot2-package.html)
plot object

## See also

[`get_usage()`](https://moohan.github.io/spaceusage/reference/get_usage.md)
