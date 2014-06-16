## Install system packages to get started

`sudo aptitude install r-base r-base-dev xorg-dev texlive-fonts-extra`  

## Download and install R 3.1

`wget http://cran.revolutionanalytics.com/src/base/R-3/R-3.1.0.tar.gz`  
`tar xzf R-3.1.0.tar.gz`
`cd R-3.1.0`  

`./configure
--with-x=no
--enable-R-shlib
--with-blas
--with-lapack
--with-readline`  

`make`  
`sudo make install`  
`sudo make install info`  