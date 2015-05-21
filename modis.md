Two satellites, Terra and Aqua, are home to a MODIS sensor, which has produced a large number of data products for over a full decade with minimal interruption. The `modis` module houses functions specifically related to processing and handling MODIS data, which includes handling of the MODIS sinusoidal projection, and mosaic operations.
***
#### Examples

##### Robust extracting and mosaicing

This example is written to be a type a follow on to the Fetching MODIS example on the [download module page](https://github.com/nasa/dnppy/wiki/download) so that users wishing to follow along precisely may easily get example data to work with. So lets assume we have a directory of some MODIS hdf files and you have had some time to fiddle with one or two in arcmap to know which layers you want, but you'd like to quickly extract all the same layers from your directory full of hdfs.
```python
    from dnppy import modis

    indir  = r"C:\Users\jwely\test"      # input directory
    layers = [3]                         # MOD11A1 fractional snow cover index
    lnames = ["FracSnowCover"]           # how we want to name this layer
    tifdir = r"C:\Users\jwely\test_tifs" # directory to place output tifs.

    modis.extract_from_hdf(indir, layers, lnames, tifdir)
```

The `indir` input could be a file list, but to allow simple batching, most functions in `dnppy` will accept a folder as an input and automatically generate a list of all files in that folder. If you want to exercise more control over which files are placed into the function, you can call the `core.list_files()` function yourself and filter it down. In this case though, we are ok with simply running the operation on the whole directory. The `layers` and `lnames` inputs will depend on the specific MODIS product you are using, and both may be lists in case you want to extract multiple layers. The `tifdir` input may also be left blank, in which case files will simply be saved in the same directory as the input hdfs.

Next, we can mosaic very easily with 
```python

    mosaicdir  = r"C:\Users\jwely\mosaics"  # directory to place MODIS mosaics
    pixel_type = "8_BIT_UNSIGNED"           # arcmap bitdepth to save rasters as
    
    modis.mosaic(tifdir, mosaicdir, "8_BIT_UNSIGNED")
```

Where `tifdir` is used as the input directory, with the same value as in the previous code snippet. In this example, the MODIS data we are working with is only 8 bit unsigned integer data, so we manually specify this instead of allowing the default 32 bit float assignment, which will make the files unnecessarily large.

And thats it! You will notice it prints a summary of the different types of MODIS data it found to mosaic, including tiles, years, days, products, and suffixes (such as those generated during extraction). The mosiac function has a lot more optional inputs that a user may wish to use, but consulting help(modis.mosaic) is the best way to get all those details.  

The [`rast_series` example](https://github.com/nasa/dnppy/wiki/time_series#rast_series-basics) will continue in the theme of this example MODIS dataset.

***
#### Function list

#####`define_projection`
Defines one or many raster image(s) as having all properties of the MODIS sinusoidal projection. Allows commercial software to properly interpret this projection type.

#####`extract_from_hdf`
Extracts individual tiffs from MODIS hdf layers with the `arcpy.ExtractSubdataset_Management` tool, and allows custom naming. Automatically invokes `define_projection` on each output MODIS tif.

#####`mosaic`
Robust method for creating mosaics from MODIS data. This function can handle a filelist containing any number of MODIS layers and products from any number of years and days, and will reliably find all raster combinations that differ only by tile, and mosaic those tiles together. This function was built to replace key functionality in the [MODIS Reprojection Tool](https://lpdaac.usgs.gov/tools/modis_reprojection_tool).