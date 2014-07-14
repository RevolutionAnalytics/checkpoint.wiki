### Install packages

You can: 

* Install packages normally like `install.packages("plyr")` or with `devtools::install_*` where `*` is `github`,  `bitbucket`, etc. If you do this, we detect packages you install and download the source files so that everything needed to reproduce your work is there - OR
* You can use `rrt_install()` to install any packages you have downloaded in your package library directory

### Load packages

Just use `library()` as you normally would. Packages from the library within your project will be loaded. **Beware:** that if a package you are loading is not in your project repository, but is in your global library of packages, it will load from the global library of packages. This is not good, and defeats the purpose of `RRT` to make work in R reproducible. 

### Version control my respository

See the [git wiki page](https://github.com/RevolutionAnalytics/RRT/wiki/Using-git-with-RRT)

### Share my RRT repository

A function in development (`?rrt_share`) attempts to make sharing easy whether via email, git, Github gist, etc. But this function is not currently accessible. 
