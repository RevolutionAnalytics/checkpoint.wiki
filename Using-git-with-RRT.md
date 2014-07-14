* [What is git?](#what-is-git)
* [git setup](#git-setup)
* [git in RRT via git2r](#git-in-rrt)
    * [Install git2r](#install-git2r)
    * [Initialize git](#initialize-git)
    * [Add files to be tracked](#add-files-to-be-tracked)
    * [Commit files](#commit-files)
    * [Push to remote repository](#push-to-remote-repository)
* [wrappers for git2r in RRT](#git2r-wrappers)
* [Collaborate/Share](#collaborate-or-share)
    * [Github](#github)
    * [Bitbucket](#bitbucket)

## __*******git integration within RRT is not currently supported, though you can always integrate git yourself*******__

### What is git?

From the [git-scm.com](http://git-scm.com/) website 

> Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.

git is an extremely powerful tool, and can go a long way towards making a project reproducible. 

A further advantage of git is that is easy to work as a single person with git, or within a group of many. 

There are many cloud hosting platforms for git repositories, including [Gitlab](https://about.gitlab.com/), [Bitbucket](https://bitbucket.org/), and [GitHub](https://github.com/). 

### git setup

Start at the `git-scm` [downloads page](http://git-scm.com/downloads) to install git. The exact way to do this depends on your operating system. To get help with git itself, the `git-scm` website has great documentation. In addition, use the `git` tag at [Stackoverflow](http://stackoverflow.com/questions/tagged/git) for questions. 

If you install `git2r` it comes with the `libgit2` C library, so you don't have to install `git` separately. But if you already have `git` installed you're good too.

### git in RRT

There are many ways to use git. You can use git from the command line/terminal if you want, or from within the RStudio IDE. A third option, which is show below, is using the R package `git2r`, which wraps the `libgit2` C library, within R itself. The advantage of this 3rd option is that you don't have to leave R to take advantage of git version control.  

#### git2r

Install git2r

```coffee
install.packages("devtools")
library("devtools")
devtools::install_github("ropensci/git2r")
library("git2r")
```

#### Initialize git

`init` initializes a git repo in your current RRT repository

```coffee
repo <- init("path/to/RRT/repository")
```

#### Add files to be tracked

Add one file at a time.

```coffee
add(object=repo, path="code.R")
```

#### Commit files

```coffee
commit(object=repo, message="I changed the plotting function to output a jpg")
```

#### Create a remote repository

```coffee
rrt_github(name="helloworld", description='description of repository')
```

#### Push files to the remote repository

.... 


#### git2r

Install git2r

```coffee
install.packages("devtools")
library("devtools")
devtools::install_github("ropensci/git2r")
library("git2r")
```

#### Initialize git

`init` initializes a git repo in your current RRT repository

```coffee
repo <- init("path/to/RRT/repository")
```

#### Add files to be tracked

Add one file at a time.

```coffee
add(object=repo, path="code.R")
```

#### Commit files

```coffee
commit(object=repo, message="I changed the plotting function to output a jpg")
```

#### Push to remote repository

```coffee
# Not done yet
```


### git2r Wrappers

`git2r` has easy to use functions for working with git. However, if you are less familiar with git, an/or just want life to be easier, we have created a few helper functions to use git within `RRT`. 

Here's a workflow you can use with RRT functions:

Git - setup

```r
git_setup()
```

Git add and commit files

```r
git_add_commit()
```


### Collaborate or Share

Using git locally is great for tracking changes. However, to collaborate with others, and to have a backup online, and take advantage of others finding your great work, it's a good idea to host your git repos on the web. The most widely used is Github. Another we'll show it Bitbucket. 

`RRT` has a function to create a Github repository called `rrt_github`, and another for Bitbucket called `rrt_bitbucket`


#### Github

```coffee
rrt_github(name="helloworld", description='description of repository')
```

#### Bitbucket

```coffee
rrt_bitbucket(name="newrepo", description="description of repository")
```

Both of these functions will ask for your username and password if they are not already stored in your `.Rprofile` file. The result of each function is a new Github or Bitbucket repository, and opens up in your default browser on function exit. 