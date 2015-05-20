The `raster` module is home to functions that can be used to analyze raster data from no one specific source. It includes statistics generation functions, subsetting, reprojecting, null data managing, correction functions, and others. Top level functions in the `raster` module have native batch processing capability.
***
#### Examples

***

#### Class list

#####`metadata`
A special dnppy metadata class for storing raster metadata in a way that allows arcpy.Raster() style handling while using numpy arrays for data manipulation. It is created for a raster image when using the `raster.to_numpy()` function, and is required as an input when saving numpy arrays as spatially referenced raster images with the `raster.from_numpy()` function.
***
#### Function list

#####`apply_linear_correction`
Runs one or more raster images through a simple linear equation, where each pixel is multiplied by a `factor` and added to an `offset` (y = mx +b). Often times, some remotely sensed raster data is compared against ground measurements and a linear correlation is found. This function can allow users to quickly apply that linear correction to all of their raster data.

#####`clip_and_snap`
Clips one or more rasters to match the extent of an input reference raster. When finished, the output rasters should be perfectly coincident with the input reference raster, which more easily allows strictly numerical manipulations without consideration for projection or georeferencing.

#####`clip_to_shape`
Simple batch clipping tool, wraps `arcpy.Clip_Management` function and uses many of the same arguments.

#####`degree_days`
A more specialized function for calculating "degree_days" as a function of minimum and maximum temperatures

#####`degree_days_accum`
A more specialized function for accumulating values in a list of raster images (presumably degree_days). Can create output rasters for the index at which critical values are reached.

#####`enf_rastlist`
Simple function to input a list of files, and remove any entry that does not lead to a real file with a raster extension. Good input sanitizing function that is used in other raster functions to avoid errors.

#####`from_numpy`
One of the workhorse functions of the `raster` module. This function inputs a numpy array and a metadata object as output from the `raster.to_numpy` function.

#####`grab_info`
Interprets filenames of common NASA EOS data products and turn it into a type of metadata called `info_object`. Calling this function on a MODIS data product for example will produce an `info_object` with attributes of product, year, j_day, tile, type, version, day, and suffix, among others.

#####`in_dir`
performs a simple search on an input directory and returns a list of all the raster files in that directory.

#####`is_rast`
For an input filepath, returns True if that filepath leads to a valid raster image, False if otherwise.

#####`many_stats`
Used to take statistics on a list of rasters, such as the average, the number of valid pixels, the standard deviation, and the sum. Has the ability to disregard NoData values as well as values outside of user defined thresholds.

#####`null_define`
Defines the NoData value on one or more rasters

#####`null_set_range`
Converts all values within a range of input numbers to the NoData value

##### `project_resample`
simple batch processor of feature or raster layers for projecting and resampling to match a reference file. Manual input of projection information is extremely tedious, but users can manipulate one raster of their study area to a certain projection, resolution, and spatial extent, then call `project_resample` to make all the rest of their data match its metadata.

##### `raster_fig` (class)
A tiny class with three methods for plotting heads up displays of raster data in python with matplotlib. Methods include `make_fig`, `update_fig`, and `close_fig`.

##### `raster overlap`
Simple function to take two input rasters and find all pixels where both input rasters have valid data. Output raster is categorical, with values of 1 where rasters overlap, and a 0 everywhere else.

##### `spatially_match`
Wraps the `project_resample` and the `clip_and_snap` functions. Allows a user to take a new set of raster images with a different projection, geographic reference, spatial extent, and resolution than another set and make one match the other with just one function call. Fairly complex function that aims to be as robust as possible.

##### `temporal_fill`
Inputs a sequence of raster images and fills gaps with the most recent data it can find in previous images. Useful for filling gaps from clouds and other noise.

##### `to_numpy`
One of the workhorse functions of the 'raster' module. It wraps the "arcpy.RasterToNumPyArray()" and returns two separate items, a `numpy.array` containing raster data, and a single `metadata` instance containing projection, resolution, and georeferencing information which can be easily passed around between `dnppy` functions, including the companion function `from_numpy`, for saving rasters to disk.