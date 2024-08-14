
Processing astronomical images requires a number of arithmetic steps such as subtracting one image from another, taking the mean (or the median) of a series of images, determining the mean pixel count value, etc.  
In operations on more than one image, the operation is usually defined on a per-pixel basis, i.e. taking the difference between two images means to return the difference in counts for every pixel.

Many software packages exist for these kind of tasks.  We recommend using python.  Python is the most versatile, since it relies on reading the image data into numpy arrays.  


### Python

With the ``astropy`` and ``numpy`` packages, ``python`` is extremely versatile for working with astronomical images. 
See the [FITS files in python](https://github.com/sibirrer/PHY517_AST443/blob/main/tutorials/FITS%20images%20in%20python.ipynb) tutorial.

Astropy has a [CCD data reduction guide](http://www.astropy.org/ccd-reduction-and-photometry-guide/v/dev/notebooks/00-00-Preface.html#software-setup-getting-started-on-your-computer) with an extensive list of [jupyter notebooks](https://github.com/astropy/ccd-reduction-and-photometry-guide/tree/main).
Most operations are done with numpy array operations. A quick start guide to numpy arrays is provided [here](https://numpy.org/doc/stable/user/quickstart.html).


### Background subtraction

The background subtraction can be performed using [photutils](https://photutils.readthedocs.io/en/stable/).
First you estimate the background following [backgroudn method](https://photutils.readthedocs.io/en/stable/background.html) for every ’science image’. 
Then you subtract the background image from each science image. Have a look at the image after background subtraction, 
the process is not trivial. You have to play with parameters in order to obtain a good result.



