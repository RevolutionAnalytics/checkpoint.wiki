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


