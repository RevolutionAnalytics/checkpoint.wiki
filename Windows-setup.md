## Windows setup

RRT should work well for Unix machines (Linux/OSX). However, for Windows, there is a little more work to do. 

In addition to R you are going to need `Rtools`. Get that at [http://cran.r-project.org/bin/windows/Rtools/](http://cran.r-project.org/bin/windows/Rtools/).  

The default in `RRT` is to use `rsync` to download packages. So on Windows, when you install `Rtools`, you should get `rsync`. However, you need to add `rsync` to your system path. To do that, you can use [Path Editor](http://patheditor2.codeplex.com/). Or just add the path yourself if you know how. 

To use `RRT` you need Rtools. However, if you don't want to bother with `rsync` and getting packages from `MRAN`, you can just get packages from CRAN by setting `mran=FALSE` in calls to `checkpoint()`, `rrt_init()`, and `rrt_refresh()`.