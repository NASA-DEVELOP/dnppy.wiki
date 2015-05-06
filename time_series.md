The `time_series` module is centered around the time_series class. One or more time_series objects should be central to any data analysis task that examines temporal relationships in datasets of raster or tabular format.

#### Use cases

Users with text data, or sequential raster images with identical spatial extents may wish to perform time specific operations on that data set. A time_series object may be easily used to perform tasks like subsetting, plotting, sorting, taking statistics, interpolating between values, sanitizing data for bad entries, and more.

This use case below is an example of using weather data downloaded from [this NOAA website](http://gis.ncdc.noaa.gov/map/viewer/#app=cdo&cfg=cdo&theme=hourly&layers=1&node=gi). Firstly, take a look at the format of this [test weather data](https://github.com/nasa/dnppy/blob/master/dnppy_install/time_series/test_data/weather_dat.txt), and take special note of the column labeled `"YR--MODAHRMN"` and the format of it. 

We want to parse this weather data, and perform a variety of manipulations on it, but first we have to get it into python.

```python
    from dnppy import textio
    
    filepath = "test_data/weather_dat.txt"       # define the text filepath
    tdo      = textio.read_DS3505(filepath)      # build a text data object

    print(tdo.headers)                           # print the headers
    print(tdo.row_data[0])                       # print the first row
```
We now have `text_data` object. To read more about `text_data` objects, check out the `textio` module.

To turn this tdo into a `time_series`, we can do

```python
    from dnppy.time_series import time_series    # import the time_series class

    ts = time_series('weather_data')             # initialize a time series named "weather_data"
    ts.from_tdo(tdo)                             # populate it with the contents of the tdo

    print(ts.headers)                            # print the headers
    print(ts.row_data[0])                        # print the first row
```
We can see that similar headers and the same row data can be found in the `time_series` object `ts`. Next we need to tell python how to interpret this data to assign times to each row. dnppy does this with python `datetime` objects from the native `datetime` module. The actual operations are hidden to the user, but we need to use `datetime` syntax to tell it how our dates are formatted like so:

```python

    timecol = "YR--MODAHRMN"                        # identify the column with time information in it
    fmt     = "%Y%m%d%H%M"                          # specify the format of strings in this column
    
    ts.define_time(timecol, fmt)                    # converts text data into datetimes
    ts.interogate()                                 # print a heads up summary of the time series
```
As we can see above, we are telling the `time_series` object `ts` to execute its internal `define_time` method with arguments specifying which column contains the time information, and the `fmt` string to use to interpret it. This specific `fmt` string is used to read strings such as `201307180054`, of format YYYYMMDDHHMMSS. ([read more on datetime formatting syntax](https://docs.python.org/2/library/datetime.html#strftime-and-strptime-behavior))

