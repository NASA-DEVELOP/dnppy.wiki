The `convert` module contains functions designed to transform files from one format to another. All functions in the `convert` module should allow one or more files to be input, to allow simple batch processing.

***
#### Function list
#####`GCMO_NetCDF`
Extracts time layers from a global climate model output netCDF layer

#####`HDF`
Extracts tifs from HDFs. Note that a [MODIS specific HDF extractor](https://github.com/nasa/dnppy/wiki/modis#extract_from_hdf) can be found in the modis module.

#####`TRMM_NetCDF`
Converts TRMM NetCDFs to .tif

