The `convert` module contains functions designed to transform files from one format to another. All functions in the `convert` module should allow one or more files to be input, to allow simple batch processing.

***
#### Function list

#####`extract_targz`
simple batch extractor of files with a tar.gz file extension, such as landsat tiles. Inputs either filelist or a directory with tar.gz files in it.

#####`GCMO_NetCDF`
Extracts time layers from a global climate model output netCDF layer.

#####`GRACE_DA_to_raster`
Converts a folder of GRACE Data Assimilation product binary files into individual tiffs or a single three-dimensional NumPy array.

For more information on GRACE Data Assimilation products, visit:
    http://drought.unl.edu/MonitoringTools/NASAGRACEDataAssimilation.aspx

#####`HDF`
Extracts tifs from HDFs. Note that a [MODIS specific HDF extractor](https://github.com/nasa/dnppy/wiki/modis#extract_from_hdf) can be found in the modis module.

#####`TRMM_NetCDF`
Converts TRMM NetCDFs to .tif

