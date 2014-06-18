* [What is Marmoset?](#what-is-marmoset)
* [Snapshots](#snapshots)
* [Diffs](#diffs)
* [Metadata](#metadata)

### What is Marmoset?

Marmoset is a distribution of R that focuses on reproducibility. Current feature sets include the Reproducible R Toolkit (RRT)

### Snapshots

Snapshots are taken X times per day, and each snapshot, unlike CRAN, holds all packages versions, including archived versions. Snapshots are done using [zfs](http://open-zfs.org/wiki/Main_Page).  All snapshots are exposed at http://marmoset.revolutionanalytics.com/snapshots/.

### Diffs

Diffs are taken between the most recent snapshot and the previous one so that one can see differences between them. The output of the diffs are exposed at http://marmoset.revolutionanalytics.com/diffs/

### Metadata

Marmoset holds metadata from each 3 hour snapshot of CRAN. Right now it only holds basic metadata, but will hold other metadata in the future. All metadata is exposed at http://marmoset.revolutionanalytics.com/metadata/.