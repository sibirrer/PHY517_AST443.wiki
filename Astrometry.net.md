
### Path

astrometry.net is installed on ``spock`` and the executables are located at ``/usr/local/astrometry/bin``.
The data files are located in  ``/astrolab/astrometry_data``.

Make sure your path variable is correctly set:
https://github.com/sibirrer/PHY517_AST443/wiki/Bash-set-up,-scripts,-and-loops

### using Astroquery API
You can also run astrometry.net through an Astroquery API without needing to install it locally.
See the instructions for the Astroquery [astrometry_net module](https://astroquery.readthedocs.io/en/latest/astrometry_net/astrometry_net.html).


### Running ``solve-field''

The executable for astrometry.net is called ``solve-field``.  Full instructions are available at [http://astrometry.net/doc/readme.html](http://astrometry.net/doc/readme.html).  
You should first set up your own _temporary_ directory for the temporary files that ``solve-field`` will write, e.g. ``/astrolab/<semester>/<username>``.  Its default is to write to ``/tmp`` which fills up rather quickly!

To solve the astrometry of a field with approximate knowledge of the center coordinates, run
```
solve-field --ra [raguess] --dec [decguess] --radius [searchrad] [filename] -m /astrolab/<semester>/<username>
```
and replacing ``[raguess]`` etc. with your estimates of the center position (in decimal degrees).  The search radius is specified in degrees.


### Looping over many files

Also see https://github.com/sibirrer/PHY517_AST443/wiki/Bash-set-up,-scripts,-and-loops .