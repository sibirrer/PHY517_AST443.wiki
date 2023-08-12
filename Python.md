# Python

### Introduction

Python is an interpreted, object-oriented, high-level programming language. An interpreted programming
language is different from a compiled language in a number of ways, but in practice it means that you need to
define all classes and functions at the top of the code, before you use them. In compiled languages some
things can appear out of order, because the compiler reads through the whole source code before making the
compiled program. Interpreted languages are read line-by-line by the interpreter, so things cannot be out of
order in the code.

### Calling python
There are a number of ways of working with python, in particular:
1. interactively on the command line (shell mode)
2. with python programs / scripts
3. through jupyter notebooks
4. through [Google Colab](https://research.google.com/colaboratory/) notebooks

#### Shell mode
In shell mode, you simply type the command ``python`` or ``python3.11`` into a terminal, which will print some details about the version of python you have installed, the date, and the commands for how to get help, credits, and licensing information. The terminal
will show ``>>>``, which means you can now type in python commands and the interpreter will execute those commands.  
Note that on the Computing Lab machines, ``python`` invokes python3.9.

#### Python programs / script
The second way to use python is in script mode. You write a text file containing all python
commands you want python to execute, in the order that you want them done. After you save this file,
which is called a script, you type ``python`` into a terminal with your script filename as the first argument,
and the python interpreter reads the script and executes it line by line.  
An example is the [rdj2aau.py](https://github.com/sibirrer/PHY517_AST443/blob/main/exoplanet/rdj2aau.py) script that you can use to convert a list of RA, Dec, JD to azimuth, altitude, and UT date.  
In this case it takes two additional filenames for the input and output files:
```
python rdj2aau.py in.txt out.txt
```
#### Jupyter notebooks
[Jupyter notebooks](https://jupyter.org/) are a great way to keep code organized and documented.  
Jupyter can be used with several kernels, including python.  Please see [here](https://github.com/sibirrer/PHY517_AST443/wiki/jupyter) for further instructions specific to this class.

#### Google Colab
[Google Colab](https://research.google.com/colaboratory/) lets you run python code (in notebook format) on Google's computers.  
This means that there is no need for you to install python on your own computer.  It also makes it easy to share your notebook with others through Google Drive and/or GitHub, and thus to work collaboratively on code.  

### Python tutorials for this class
[General python tutorial](https://github.com/sibirrer/PHY517_AST443/blob/main/tutorials/Python%20Primer%20notebook.ipynb)  
Data file for python tutorial: [test_data.txt](https://github.com/sibirrer/PHY517_AST443/blob/main/tutorials/test_data.txt)
<!--[spec-4561-55614-0126.fits](https://github.com/sibirrer/PHY517_AST443/blob/main/tutorials/python_tutorial/spec-4561-55614-0126.fits)-->

[Python notebook](https://github.com/sibirrer/PHY517_AST443/blob/main/tutorials/FITS%20images%20in%20python.ipynb) on reading FITS files, numpy, plotting histograms.   
Fits files: [00000025.BIAS.FIT](https://github.com/sibirrer/PHY517_AST443/blob/main/tutorials/00000025.BIAS.FIT) , [00000026.BIAS.FIT](https://github.com/sibirrer/PHY517_AST443/blob/main/tutorials/00000026.BIAS.FIT)

Older tutorials in python 2.7:
[Python primer](https://github.com/sibirrer/PHY517_AST443/blob/main/documents/python_primer.pdf), [notebook](https://github.com/sibirrer/PHY517_AST443/blob/main/tutorials/python_tutorial/Astro_Lab_Python_Tutorial.ipynb)

### Installing python on your laptop

Python is available for all common operating systems.  The easiest way to install it is through [anaconda](https://docs.continuum.io/anaconda/).  Anaconda includes all the packages needed for this lab, in particular numpy and astropy.  Anaconda does take up significant disk space, so instead you could install miniconda along with the packages you need.

### Python on the Astro Computing Cluster
By default, ``python`` on uhura starts ``python3.9``.  To work with another ``python`` version, along with ``astropy``, ``numpy``, ``scipy`` and ``matplotlib`` compatible with this version, you should install your own copy of ``python3`` through ``miniconda`` as this ([video version of these instructions](https://www.youtube.com/watch?v=3RFLMLoNeLM)).
It is recommended to work with the system python, if possible.

Note that if running ``jupyter`` remotely with window-formatting is prohibitively slow.  However, we have a work-around to use your laptop's browser to work with a ``jupyter`` notebook running on a lab machine (e.g. uhura); see [here](https://github.com/sibirrer/PHY517_AST443/wiki/jupyter). 

### Other python resources
Excellent tutorials and resources are available on the webpage for [Prof. Zingale's python class](http://bender.astro.sunysb.edu/classes/python-science/).
