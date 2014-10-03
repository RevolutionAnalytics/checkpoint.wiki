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


