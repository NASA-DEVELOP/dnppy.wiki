dnppy is comprised of several modules, each with its own purpose. Each of these modules, and functions within these modules may be used in the same way. 

```python
>>> from dnppy import modis
```
The code above will import the modis module from dnppy, you will learn more about the other modules later. Once you have decided which module you are interested, you can get help straight from your interpreter (such as IDLE). For example: 

The `modis` module has a function within it called `mosaic_modis`. Users can call this function from any python script or shell with:

```python
>>> from dnppy import modis         # import the modis module from dnppy
>>> modis.mosaic_modis(filelist)    # execute the mosaic_modis function
>>> help(modis)                     # print list of functions in modis
>>> help(modis.mosaic_modis)        # print detailed help for this function
```
similarly, some modules and classes can share names, such as the `time_series` module. These can be used with

```python
>>> from dnppy import time_series    # imports time_series module
>>> ts = time_series.time_series()   # creates time_series class isntance
```
Creates variable with name `ts` as a `time_series` object, with all of the inherent methods and properties. 

```python
>>> from dnppy.time_series import rast_series
>>> rs = rast_series()
```

You can explore the modules of dnppy right from the sidebar, and browse each ones functions and classes to get a better idea what might be useful to you.
