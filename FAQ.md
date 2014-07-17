### Why RRT?

To make R work more reproducible. 

### Why are packages installed locally within each RRT repository?

This behavior is similar to that of other smartly constructed languages like Node or Ruby that install packages within each project you work on. This has many benefits: 

* Packages are isolated from one another across projects, so you can have different versions in different projects and they won't affect one another. Additionally, 

### Why a manifest file?

The `rrt_manifest.yml` file has a record of all important details for your project. One benefit of this is that it should include ALL the important details for creating the environment in which to reproduce your work (assuming your code works, etc). The manifest file isn't like a Puppet or Docker recipe that runs code, etc., but just makes sure that it knows about all the R packages and system dependencies needed, and where and when  you got your packages. 

### Why a user manifest file?

The `user_manifest.yml` file lets you have an easy way of specifying non-standard locations of R packages. For example, if you are using an R package that is only on Github, you can put an entry in your `user_manifest.yml` file like 

```
Github:
  - hadley/devtools
```

### What's a .yml file?

`.yml` is a [yaml file](http://en.wikipedia.org/wiki/Yaml). This is a standard way to define configuration settings across languages. It's contents are just plain text - you can open it in any text editor, or print on the command line like `cat rrt_manifest.yml`

### How do I find out what packages are installed in my RRT repository?

You can do this a number of ways, including looking manually in a file directory GUI tool on your computer, or in your IDE, or via `installed.packages(lib.loc = '<path to library in your repo>')`. 

OR, you can use the convenience function we include in `RRT` to make it easy to find out what packages are installed. 

```r
rrt_installed_pkgs()
```

```r
  Package Version
1 stringr   0.6.2
2  taxize   0.3.0
```