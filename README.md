# quadfit

[![R-CMD-check](https://github.com/Jeremiah-PG/quadpaper/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/Jeremiah-PG/quadpaper/actions/workflows/R-CMD-check.yaml)

## Overview

This R package was developed for the BST 260 extra credit assignment.
It performs quadratic regression on simulated data that were plotted
by hand and subsequently extracted from graph paper.

The package includes functions for data simulation, least-squares
estimation, confidence interval calculation, visualization and
Monte Carlo validation of standard errors.

## Installation

```r
remotes::install_github("Jeremiah-PG/quadpaper")
```

## Usage

```r
library(quadfit)
```

## Building the vignette

Clone this repository, open the RStudio project and run:

```r
devtools::build_vignettes()
```

## Running tests

```r
devtools::test()
```

## Checking the package

```r
devtools::check()
```