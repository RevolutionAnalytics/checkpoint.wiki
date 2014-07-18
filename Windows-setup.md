## Windows setup

RRT should work well for Unix machines (Linux/OSX). However, for Windows, there is a little more work to do. 

In addition to R you are going to need `Rtools`. Get that at [http://cran.r-project.org/bin/windows/Rtools/](http://cran.r-project.org/bin/windows/Rtools/).  

The default in `RRT` is to use `rsync` to download packages. So on Windows, when you install `Rtools`, you should get `rsync`. For now, if you are on Windows, we skip `rsync`, and use `download.file()` with your default download method instead