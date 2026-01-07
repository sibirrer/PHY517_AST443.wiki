[Astrometry.net](https://astrometry.net/) is a tool to determine the location of an image on the sky.  There is a [web interface](https://nova.astrometry.net/) for solving individual images, but when you are solving many images (e.g. for the exoplanet lab), it is preferable to [download](https://astrometry.net/use.html) it.  If you download it to your laptop, make sure to also download the [index files](http://data.astrometry.net/) (i.e. reference star catalogs).  Astrometry.net is installed on the computing cluster.

### Python set-up

Make sure the relevant python packages are installed.  Follow [these instructions](https://github.com/anjavdl/PHY517_AST443/wiki/Python) to do so for the computing cluster. 

*Note:*  if you still get python errors after `pip install`-ing astropy, try to install your own python environment via Miniconda and astropy (see python wiki page).

### Path

Make sure your path variable is correctly set:
https://github.com/anjavdl/PHY517_AST443/wiki/Bash-set-up,-scripts,-and-loops

### Running ``solve-field''

The executable for astrometry.net is called ``solve-field``.  Full instructions are available at [http://astrometry.net/doc/readme.html](http://astrometry.net/doc/readme.html).  
You should first set up your own _temporary_ directory for the temporary files that ``solve-field`` will write, e.g. ``/astrolab/<semester>/<username>``.  Its default is to write to ``/tmp`` which fills up rather quickly!

To solve the astrometry of a field with approximate knowledge of the center coordinates, run
```
solve-field --ra [raguess] --dec [decguess] --radius [searchrad] [filename] -m /astrolab/<semester>/<username>
```
and replacing ``[raguess]`` etc. with your estimates of the center position (in decimal degrees).  The search radius is specified in degrees.

### Looping over many files

Also see https://github.com/anjavdl/PHY517_AST443/wiki/Bash-set-up,-scripts,-and-loops .