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

![](http://f.cl.ly/items/3R032L3L3j422A03252i/Screen%20Shot%202014-06-16%20at%206.28.50%20PM.png)

You can click on each green button to get to more detailed data for each repository

![](http://f.cl.ly/items/0f0o2M1W243v3U1F1P43/Screen%20Shot%202014-06-16%20at%206.30.04%20PM.png)

Or get a list of repositories on the command line 

```r
rrt_repos_list()
```