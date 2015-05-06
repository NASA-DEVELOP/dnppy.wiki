The `time_series` module is centered around the time_series class. One or more time_series objects should be central to any data analysis task that examines temporal relationships in datasets of raster or tabular format.

#### Use cases

Users with text data, or sequential raster images with identical spatial extents may wish to perform time specific operations on that data set. A time_series object may be easily used to perform tasks like subsetting, plotting, sorting, taking statistics, interpolating between values, sanitizing data for bad entries, and more.

Users can get started with the time_series module as follows

```python

from dnppy import textio
from dnppy.time_series import time_series

filepath    = r"test_data\weather_dat.txt"      # define filepath with text data
tdo         = textio.read_DS3505(filepath)      # build a "text data object" (tdo)

ts = time_series('weather_data')                # initialize a time series named "weather_data"
ts.from_tdo(tdo)                                # populate it with the contents of the tdo

print ts.headers                                # view the headers of this time series

timecol = "YR--MODAHRMN"                        # identify the column with time information in it
fmt     = "%Y%m%d%H%M"                          # specify the format of strings in this column

ts.define_time(timecol, fmt)                    # converts text data into datetimes
ts.interogate()                                 # print a heads up summary of the time series
```

#### Function list