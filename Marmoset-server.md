* [What is Marmoset?](#what-is-marmoset)
* [MRAN](#mran-marmoset-r-archive-network)
* [Diffs](#Diffs)
* [Metadata](#Metadata)

### What is Marmoset?

Marmoset is a distribution of R that focuses on reproducibility.  
Current feature sets include the Reproducible R Toolkit (RRT)

### MRAN (Marmoset R Archive Network)

MRAN is downstream snapshot of CRAN. MRAN is a series of snapshots that are taken X times per day, and each snapshot holds all versions of a package conveniently in the same location. Snapshots are created using [ZFS](http://open-zfs.org/wiki/Main_Page). The MRAN server is specifically using [ZFS-on-Linux](http://zfsonlinux.org/).  
ZFS was chosen as the snapshot method for MRAN as it works on the block level, not the file level like many other tools. It is also very space efficient. ZFS snapshots only take up the amount of space that has changed between the snapshot and the 'live' file system. i.e. very small when looking at the daily churn of R packages, but great space savings when looking at the ecosystem of packages hosted on CRAN as a whole over the course of a year.  
MRAN snapshots are taken using the GMT time zone as the basis for dates.  
 
All MRAN snapshots are exposed at http://marmoset.revolutionanalytics.com/snapshots/

### Diffs

The `zfs diff` command is the method that diffs are created with. Diffs are taken between the most recent snapshot and the previous snapshot so that RRT or a user can compare differences between them.  

The output of the diffs are exposed at http://marmoset.revolutionanalytics.com/diffs/

### Metadata

RRT creates metadata from each 3 hour snapshot of source packages. Right now it only holds basic metadata, but will hold additional metadata in the future. All metadata is exposed at:  

http://marmoset.revolutionanalytics.com/metadata/