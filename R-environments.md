## Using RRT in different R environments

We recommend either using R from the command line/terminal or from within RStudio. 

### From command line

Simply go to the folder that holds your RRT repository, or the one you would like to make an RRT repository, and then start R, as follows:

```r
cd yourrepo
R
```

Executing the command `R` will start R in that directory, and use the custom `.Rprofile` file that RRT creates for you and the package directory in your project, instead of the global one. If that repo is not an RRT repository yet, then simply run `rrt(snapshotdate="<date>")` to initialize your folder as an RRT repository.

### From RStudio IDE

RStudio has the concept of Projects. These are separate work environments within the RStudio IDE in which you are presented with only the files in the project directory, and remembers previous state of your work in that Project.  If you are not in a RStudio Project, RStudio will use the global `.Rprofile` file, and the global package directory, which is not what we want. 

### From R.app (the R GUI)

As far as I know, this doesn't work since you can't start R in this app from a certain directory, which is sort of needed for proper functioning of RRT. 