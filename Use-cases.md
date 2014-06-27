## Use case 1: Start from scratch

Initialize an RRT repository (note that by default RRT functions work from the current working directory)

```r
rrt_init()
```

Write some code, for example you may put the following code into a file called `code.R`

```r
library(ggplot2)
ggplot(mtcars, aes(mpg, cyl)) +
  geom_point()
```

Then you can refresh the RRT repo

```r
rrt_refresh()
```

Refreshing the repo looks for any new packages used in your code, and downloads those to your repository. 

## Use case 2: You already have some work done

In this use case, you've already written some code and you want to make your work an RRT repository. 

You still need to initialize the repository using `rrt_init()`. After initializing, if you make additional changes, remember to run `rrt_refresh()` again to pick up any code changes. 

__Note about installation:__ Packages are not installed in your RRT repository using `rrt_init` and `rrt_refresh`. Those two functions only download packages. Run `rrt_install` to install packages in your repository. You may have a package installed in your global library directory on your machine, but `rrt_install` installs within your repository. 