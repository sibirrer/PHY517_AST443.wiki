## Unix, Linux, Mac OS X

Most astronomical software is run on some variant of Unix.  On a Mac, you can access the underlying "X" system through the Terminal (under Utilities) or X11 (or [XQuartz](https://www.xquartz.org/)).  Any Unix/Linux system comes with powerful command line tools.  A cheat-sheet for the most common Unix commands can be found [here](https://files.fosswire.com/2007/08/fwunixref.pdf).

### bash

The bash shell (your default command line environment on many systems) is in itself a pretty powerful programming language.  A description is found here:  
http://www.tldp.org/LDP/abs/html/ .   
Instructions for how to set up bash on the computers in the Lab, and useful examples for the class, are found [here](https://github.com/anjavdl/PHY517_AST443/wiki/Bash-set-up,-scripts,-and-loops).


***

## Programming

### python

Python is becoming ubiquitous in astronomy (and many other fields!).  Many astro packages have been written for, or ported to, python.  The easiest way to install python is via the anaconda platform:  
https://www.continuum.io/downloads  
The python package [astropy](https://www.astropy.org/) contains many functions useful for astronomy, including working with astronomical images in fits format, and is included in anaconda by default.  If you are using a different platform, make sure to install astropy.  
A helpful feature of python is that a lot of documentation is available on the web.

### github

GitHub is a platform for code repositories, which makes it easy for multiple people to work on one piece of software, while keeping track of changes and version.  In addition, it comes with wiki pages for documentation, and "issues" for discussion threads.  Code can be accessed via command-line, in the browser, or apps.  
https://github.com/  
Here is a starter tutorial video:  
https://www.youtube.com/watch?v=2g9lsbJBPEs  
along with a "Getting Started" repository:  
https://github.com/drphilmarshall/GettingStarted

***

## Astro Software

### ds9

Versatile tool for viewing fits files (images).  
http://ds9.si.edu/site/Home.html

### Astropy fits handling

Astropy has a very convenient interface for handling fits data. We refer to the official 
[fits handling tutorial](https://docs.astropy.org/en/stable/io/fits/) for examples and use cases.

How to make a multi-filter RGB color image with astropy? See [example using astropy with matplotlib](https://docs.astropy.org/en/stable/visualization/rgb.html)



### Source Extractor

Source Extractor is used to extract object catalogs from astronomical images.  
http://www.astromatic.net/software/sextractor  
http://astroa.physics.metu.edu.tr/MANUALS/sextractor/Guide2source_extractor.pdf  
The website http://www.astromatic.net/ also hosts many other useful astronomy software packages.

### topcat

Helpful for interactive viewing of large catalogs, including in fits or VOTable format.  Can interface with ds9 via the samp protocol.  
http://www.star.bris.ac.uk/~mbt/topcat/


### Astroalign
[ASTROALIGN](https://github.com/quatrope/astroalign) is a python module that will try to align two stellar astronomical images, especially when there is no WCS information available.
It does so by finding similar 3-point asterisms (triangles) in both images and deducing the affine transformation between them.


### Glob
[Glob](https://docs.python.org/3/library/glob.html) is a standard python library.
Glo imports all files in a given directory. Makes it easy to import without having to distinguish names.


### Photutils
[Photutils](https://photutils.readthedocs.io/en/stable/) is a Python library that provides commonly-used tools and key functionality for detecting and performing photometry of astronomical sources. Tools are provided for background estimation, star finding, source detection and extraction, aperture photometry, PSF photometry, image segmentation, centroids, radial profiles, and elliptical isophote fitting. It is a coordinated package of Astropy and integrates well with other Astropy packages, making it a powerful tool for astronomical image analysis.

### CCDProc
[CCDProc](https://ccdproc.readthedocs.io/en/latest/) s is an Astropy affiliated package for basic data reductions of CCD images. It provides the essential tools for processing of CCD images in a framework that provides error propagation and bad pixel tracking throughout the reduction process.





***

## (Web-based) helpful tools

### astrometry.net  

Input an image of the sky, and astrometry.net will tell you exactly what part of the sky it is showing.  If given an input FITS image, it will return a FITS image with the correct astrometric header, so that pixel coordinates are mapped to (R.A., Dec.) coordinates.  astrometry.net can also be installed locally on your computer.  
http://astrometry.net/  

### Stellarium
What is observable at night? How does the night sky look
without clouds? What bright stars are nearby my target?
You can find it with the stellarium App.
https://stellarium.org


### StarAlt

Web tool to help plan observations.  
https://astro.ing.iac.es/staralt/

### Heavens Above

Has lots of useful information beyond satellite information, such as twilight times, and a full sky viewer.  
http://www.heavens-above.com/  

### Simbad

Astronomical database:  
http://simbad.u-strasbg.fr/simbad/

### NED

Database for extragalactic objects:  
https://ned.ipac.caltech.edu/

### AAVSO Finding Charts

The American Association of Variable Star Observers has a nice finding chart tool:  
https://www.aavso.org/apps/vsp/
