dnppy is comprised of several modules, each with its own purpose. Each of these modules, and functions within these modules may be used in the same way. For example: 

The `modis` module has a function within it called `mosaic_modis`. Users can call this function from any python script or shell with:

```python
    >>> from dnppy import modis         # import the modis module from dnppy
    >>> modis.mosaic_modis(filelist)    # execute the mosaic_modis function
    >>> help(modis)                     # print help summary for modis module
    >>> help(modis.mosaic_modis)        # print help summary for only the 
                                        # mosiac_modis function
```

similarly, some modules and classes can share names, such as the `time_series` module. These can be used with

```python
    >>> from dnppy.time_series import time_series
    >>> ts = time_series()
```

Create variable with name `ts` as a `time_series` object, with all of the inherent methods and properties.

You can explore the modules of dnppy right from the sidebar!
