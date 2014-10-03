## checkpoint

Part of the Reproducible R Toolkit

`checkpoint` is a package to help do reproducible work in R. 

## Where to get started? 

Check out: 

* [Examples](https://github.com/RevolutionAnalytics/checkpoint/wiki/Examples)
* [How do I?](https://github.com/RevolutionAnalytics/checkpoint/wiki/How-Do-I%3F)
* [Use cases: various workflows](https://github.com/RevolutionAnalytics/checkpoint/wiki/Use-cases)
* [FAQ](https://github.com/RevolutionAnalytics/checkpoint/wiki/FAQ)



## checkpoint-server

For information about checkpoint-server, refer to https://github.com/RevolutionAnalytics/checkpoint-server


## Examples

### Create a checkpoint project

Create a folder that you want your project in, *OR* go to a folder you already have a project in. Let's say the folder is called `~/myproject`. Then run:

```r
checkpoint(snapshotdate = "2014-09-17")
```

You should now have a RRT repository


### Refresh repository

To update the packages in the project, simply run `checkpoint()` again(). 

```r
checkpoint(snapshotdate = "2014-09-17")
```


## Use cases

### Use case 1: Start from scratch

Initialize an RRT repository (note that by default RRT functions work from the current working directory)

```r
checkpoint(snapshotdate = "2014-07-11")
```

Write some code, for example you may put the following code into a file called `code.R`

```r
library(ggplot2)
ggplot(mtcars, aes(mpg, cyl)) +
  geom_point()
```

Then you can refresh the RRT repo. No need to pass in the `snapshotdate` parameter again, just call `checkpoint()` with no parameters. 

```r
checkpoint()
```

Refreshing the repo looks for any new packages used in your code, and downloads those to your repository. 

### Use case 2: You already have some work done

In this use case, you've already written some code and you want to make your work an RRT repository. 

You still need to initialize the repository using `checkpoint()`. After initializing, if you make additional changes, remember to run `checkpoint()` again to pick up any code changes. 


