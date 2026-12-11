
<!-- README.md is generated from README.Rmd. Please edit that file -->

# spaceusage

<!-- badges: start -->

[![R-CMD-check](https://github.com/Moohan/spaceusage/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/Moohan/spaceusage/actions/workflows/R-CMD-check.yaml)
<!-- badges: end -->

Report on disk usage on the Public Health Scotland Linux network. The package scans a named folder beneath `/conf`, summarises where the space is used, and can query group membership through the host’s `getent` command. These functions depend on the host’s mounts, directory records and your access permissions.

## Installation

Install the development version from GitHub:

``` r
# install.packages("remotes")
remotes::install_github("Moohan/spaceusage")
```

## Example

On the PHS host, substitute a folder beneath `/conf` that you can access:

``` r
library(spaceusage)

usage <- get_usage("example-drive")
plot_usage(usage)
```

To look up users in a group, run `get_group_membership("example-group")` with the actual group name. Results can include filenames and staff names; check who can see the output before sharing it.

See the [function reference](https://moohan.github.io/spaceusage/) and the [MIT licence](LICENSE.md).
