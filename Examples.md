## Some examples...

### First, install `RRT`

```r
install.packages("devtools")
library("devtools")
devtools::install_github("RevolutionAnalytics/RRT")
library("RRT")
```

### Create an RRT repository

```r
rrt_init()
```

You should now have a RRT repository

#### Or create a repo interactively

```r
rrt_init(interactive=TRUE)
```

### Browse your RRT repositories

```r
rrt_browse()
```

Should open up a web page in your default browser
