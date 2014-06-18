**Installation**

Get dependencies (`git2r` and `miniCRAN`) that are not on CRAN

```coffee
install.packages("devtools")
library("devtools")
```

```coffee
devtools::install_github("ropensci/git2r", "andrie/miniCRAN")
```

Then install `RRT`

```coffee
devtools::install_github("RevolutionAnalytics/RRT")
library("RRT")
```