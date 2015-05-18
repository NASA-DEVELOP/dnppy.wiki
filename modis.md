Two satellites, Terra and Aqua, are home to a MODIS sensor, which has produced a large number of data products for over a full decade with minimal interruption. The `modis` module houses functions specifically related to processing and handling MODIS data, which includes handling of the MODIS sinusoidal projection, and mosaic operations.
***
#### Examples

##### Robust extracting and mosaicing

```python
example here
```

***
#### Function list

#####`define_projection`
Defines one or many raster image(s) as having all properties of the MODIS sinusoidal projection. Allows commercial software to properly interpret this projection type.

#####`extract_from_hdf`
Extracts individual tiffs from MODIS hdf layers, and allows custom naming. Automatically invokes `define_projection` on each output tiff.

#####`mosaic`
Robust method for creating mosaics from MODIS data. This function can handle a filelist containing any number of MODIS layers and products from any number of years and days, and will reliably find all raster combinations that differ only by tile, and mosaic those tiles together. This function was built to replace key functionality in the [MODIS Reprojection Tool](https://lpdaac.usgs.gov/tools/modis_reprojection_tool).