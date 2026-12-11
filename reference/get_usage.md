# Get the space usage of a given drive

Given a drive name e.g. "hsciipd", "social-care", "linkage/output" etc.
it will return the usage data. This will include all files, their
locations, sizes, owners (with full name), and modification dates.

## Usage

``` r
get_usage(drive)
```

## Arguments

- drive:

  a drive name e.g. "hscdiip" for "/conf/hscdiip"

## Value

a [tibble](https://tibble.tidyverse.org/reference/tibble-package.html)
