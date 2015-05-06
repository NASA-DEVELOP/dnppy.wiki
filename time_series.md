The `time_series` module is centered around the time_series class. One or more time_series objects should be central to any data analysis task that examines temporal relationships in datasets of raster or tabular format.

#### Use cases

Users with text data, or sequential raster images with identical spatial extents may wish to perform time specific operations on that data set. A time_series object may be easily used to perform tasks like subsetting, plotting, sorting, taking statistics, interpolating between values, sanitizing data for bad entries, and more.

This use case below is an example of using weather data downloaded from [this NOAA website](http://gis.ncdc.noaa.gov/map/viewer/#app=cdo&cfg=cdo&theme=hourly&layers=1&node=gi). 

Firstly, take a look at the format of this [test weather data](https://github.com/nasa/dnppy/blob/master/dnppy_install/time_series/test_data/weather_dat.txt), and take special note of the column labeled `"YR--MODAHRMN"`. 

The first two rows look like this
```python
 USAF  WBAN YR--MODAHRMN DIR SPD GUS ...
 723095 93719 201307180054 ***   0 *** ...
```
