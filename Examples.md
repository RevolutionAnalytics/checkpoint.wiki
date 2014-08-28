* [Install RRT](#install-rrt)
* [Create an RRT repository](#create-an-rrt-repository)
    * [without user input](#create-a-repo-without-user-input)
    * [with user input](#or-create-a-repo-interactively)
* [Refresh repository](#refresh-repository)
* [Install packages](#install-packages)
* [Package compatibility check](#package-compatibility-check)
* [Browse your RRT repositories](#browse-your-rrt-repositories)
* [Get a list of repositories within R](#get-a-list-of-repositories-within-r)
* [Clean out packages from an RRT repository](#clean-packages)
* [Starting R from a repo](#starting-r-from-a-repo)
* [Get packages from MRAN ](#get-packages-from-mran)
* [Clean ('sweep') out all packages from your repository](#clean)
* [Note about RStudio](#notes)

### Install `RRT`

On Linux, get xml C library first (on the command line)

```
(sudo) apt-get update
(sudo) apt-get install r-cran-xml
```

You may need libcurl too. Do report in the issues tab if you run into this problem.

In an `R` session

```coffee
install.packages("devtools")
library("devtools")
```

<!-- 
```coffee
devtools::install_github("andrie/miniCRAN")
```

_Optionally_, install `git2r` to use git from within R. `git2r` is in Enhances in `RRT`, so you don't need it to install `RRT`

```coffee
devtools::install_github("ropensci/git2r")
```
-->

Then install `RRT`

```coffee
devtools::install_github("RevolutionAnalytics/RRT")
library("RRT")
```

### Create an RRT repository

#### Create a repo without user input

Create a folder that you want your project in, *OR* go to a folder you already have a project in. Let's say the folder is called `~/mynewrepository`. Then run:

```r
checkpoint(snapshotdate = "2014-07-14")
```

```r
Checking to see if repository exists already...
Creating repository ~/mynewrepository
Checing to make sure rrt directory exists inside your repository...
Creating rrt directory ~/mynewrepository/rrt/lib/x86_64-apple-darwin13.1.0/3.1.0
Looking for packages used in your repository...
Writing repository manifest...

>>> RRT initialization completed.
```
You should now have a RRT repository

#### Or create a repo interactively

This process will ask you questions

```r
checkpoint(snapshotdate = "2014-07-14", interactive=TRUE)
```

```r
Repository name (default: random name generated):
somenewrepo # user entered

Repository path (default: home directory + repository name):
 # user left blank

Repository author(s) (default: left blank):
Scott Chamberlain # user entered

Repo license (default: MIT):
GPL-2 # user entered

Repo description (default: left blank):
A repository for research on x, y, and z # user entered

Repo remote git or svn repo (default: left blank):
https://github.com/sckott/somenewrepo # user entered
```

With similar message as above for other checks

```r
Checking to see if repository exists already...
Creating repository /Users/sacmac/somenewrepo
Checing to make sure rrt directory exists inside your repository...
Creating rrt directory /Users/sacmac/somenewrepo/rrt/lib/x86_64-apple-darwin13.1.0/3.1.0
Looking for packages used in your repository...
Writing repository manifest...

>>> RRT initialization completed.
```

### Refresh repository

To make `RRT` as simple as possible, there is a function called `rrt_refresh()`, used to update the packages installed locally in your repository by looking through the repository files again for new packages. However, you only need to run `checkpoint()` again, as we know you already have an `RRT` repository, so we run `rrt_refresh()` instead of `rrt_init()`. After we initiated a new repo above with `rrt_init()` we may add some code in a `code.R` file. Then we want to update the packages in the repo, which can be done with `checkpoint()`. Note that we don't have to pass in the repo path (unless your current working directory isn't the folder in question) or the `snapshotdate` parameter. 

```r
checkpoint()
```

```r
Checking to make sure repository exists...
Checking to make sure rrt directory exists inside your repository...
Looking for packages used in your repository...
Getting new packages...
Creating new folders: ~/mynewrepository/rrt/lib/x86_64-apple-darwin13.1.0/3.1.0/src/contrib
trying URL 'http://cran.r-project.org/src/contrib/plyr_1.8.1.tar.gz'
Content type 'application/x-gzip' length 393233 bytes (384 Kb)
opened URL
==================================================
downloaded 384 Kb

trying URL 'http://cran.r-project.org/src/contrib/Rcpp_0.11.2.tar.gz'
Content type 'application/x-gzip' length 2004313 bytes (1.9 Mb)
opened URL
==================================================
downloaded 1.9 Mb

Writing repository manifest...

>>> RRT refresh completed.
```

As you can see `checkpoint()` scans the repo for new packages used, downloads them if any new ones, and updates the manifest file.

### Install packages

In addition to downloading packages, `checkpoint()` installs any packages that are downloaded, but not yet installed. The package download and installation steps are separate, but we do them all in one step with the `checkpoint()` function so you don't have to worry about it. 

### Package compatibility check

This will be done by `rrt_compat()` - this function is not done yet...

### Browse your RRT repositories

This function uses `rrt_repos_list()` (see below) internally, and uses the `whisker` R package to build a series of web pages to easily understand what RRT repos exist on your machine, their details, etc. 

```r
rrt_browse()
```

Should open up a web page in your default browser

![](http://f.cl.ly/items/3R032L3L3j422A03252i/Screen%20Shot%202014-06-16%20at%206.28.50%20PM.png)

You can click on each green button to get to more detailed data for each repository

![](http://f.cl.ly/items/0f0o2M1W243v3U1F1P43/Screen%20Shot%202014-06-16%20at%206.30.04%20PM.png)

### Get a list of repositories within R

```r
rrt_repos_list()
```

```r
No. repos: 8 
First 10 repo ids : 29307e120a662d571bfd9fa1395f426e, 277c8be765b8fa66fb8180204459d408, 8ebc7000ea66165b24ba492d99a729fc, 543e3adeb00dfec82628addcb2dffbb4, 4177de12146511bf69a6d6cec69eb8d2, 1a6f0d8a387c0854464d260da141a9ea, 837809181e43446a37f550c0ef38c125, 0b34a89dda7b251d24c39fd90bf9881c
```

```r
rrt_repos_list()[[1]]
```

```r
$repo
[1] "~/howdydoody//rrt/rrt_manifest.txt"

$InstalledWith
[1] "RRT"

$InstalledFrom
[1] "source"

$RRT_version
[1] "0.0.1"

$R_version
[1] "3.1.0"

$DateCreated
[1] "2014-20-16"

$PkgsInstalledAt
[1] "/Users/sacmac/howdydoody//rrt/lib/x86_64-apple-darwin13.1.0/3.1.0"

$RepoID
[1] "29307e120a662d571bfd9fa1395f426e"

$Packages
[1] "colorspace,dichromat,digest,ggplot2,gtable,labeling,MASS,munsell,plyr,proto,RColorBrewer,Rcpp,reshape2,scales,stringr,lattice"

$SystemRequirements
[1] ""

$repo_root
[1] "~/howdydoody/"
```

### Clean packages

Defaults to your current working directory, and cleans out all installed packages, and their sources. Or you can pass in a list of packages in a vector or list. 

```coffee
rrt_sweep()
```


### Starting R from a repo

If you start R from a RRT repository R will use the repository specific `.Rprofile` file and look for packages in the repository to install instead of the global R packages library. 

### Get packages from MRAN 

Note: this doesn't install them, only downloads them. 

```r
install_mran(...)
```

**Note: This function isn't operational yet, but will be soon, and will behave much like `install_github()` from devtools package, but will get packages from MRAN**

### Clean

You can clean out all package sources and installed packages from your repository with a single easy to use function: `rrt_sweep()`. This defaults to work from your current working directory, and deletes all package sources and installed packages. This basically creates a clean slate in your `rrt/` directory in your respository. Your manifest file is unchanged though to retain metadata important to replication of your efforts.



```r
rrt_sweep()
``` 

```r
Checking to make sure repository exists...
Checing to make sure rrt directory exists inside your repository...
Package sources removed
Your repository packages successfully removed:
abind
doMC
foreach
iterators
itertools
plyr
Rcpp
testthat
``` 

This leaves you with all your personal files, your `rrt/` directory, and your manifest file intact. 

### Notes

When using RStudio, the IDE wants to restart on before certain package installations. This can be solved by running R in your terminal, or just running R.app. I'll try to fix this ASAP. 