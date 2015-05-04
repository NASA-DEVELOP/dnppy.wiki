dnppy is comprised of several modules, each with its own purpose. Each of these modules, and functions within these modules may be used in the same way. For example: 

The `modis` module has a function within it called `mosaic_modis`. Users can call this function from any python script or shell with:

```python
    >>> from dnppy import modis
    >>> modis.mosaic_modis(filelist)
```

similarly, some modules and classes can share names, such as the `time_series` module. These can be used with either of the following.

```python
    >>> from dnppy import time_series
    >>> ts = time_series()
```

or, since the `time_series` class is actually within the `time_series` module,

```python
    >>> from dnppy.time_series import time_series
    >>> ts = time_series()
```

Both options above will work, and create variable with name `ts` as a `time_series` object, with all of the inherent methods and properties.

Remember, if you want more help with a module or function, use pythons `help` function. For example:
```python
    >>> from dnppy import time_series
    >>> help(time_series)
```

You can explore the modules of dnppy right from the sidebar!
