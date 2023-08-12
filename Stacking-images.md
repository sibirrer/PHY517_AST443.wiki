# Stacking images

Often, we want to ``co-add'' images to create an image with higher signal-to-noise. 
To do so, you need to find a (relative) astrometric solution between two (or more) images.

To align images, there are python software available, such as:
- [astroalign](https://pypi.org/project/astroalign/)
- [astrometry.net](http://astrometry.net)

 
Combining images can be done with [swarp](https://www.astromatic.net/software/swarp/), [astroalign](https://pypi.org/project/astroalign/), or your own tools.


With swarp:

```
swarp *.fits
```
(where *.fits should expand to a list of the images that you want to co-add).  By default, swarp will perform a median-coadd, i.e. a given output pixel is the median of the input pixels.  Consult the [manual](https://raw.githubusercontent.com/astromatic/swarp/legacy_doc/prevdoc/swarp.pdf) if you would like to change this.  Also note that if you have created a bad pixel map, swarp can use this when co-adding (i.e. ignore pixels with zero weight in the combination).

You will probably want to run Source Extractor on the combined image.  For best results, you need to tell Source Extractor the effective exposure of each pixel, which you can do with the weight map that swarp created (by default, ``coadd.weight.fits``).  For example, the call to source extractor would be:
```
sex coadd.fits -WEIGHT_IMAGE coadd.weight.fits -WEIGHT_TYPE MAP_WEIGHT
```