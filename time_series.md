The `time_series` module is centered around the time_series class. One or more time_series objects should be central to any data analysis task that examines temporal relationships in datasets of raster or tabular format.

#### Use cases

Users with text data, or sequential raster images with identical spatial extents may wish to perform time specific operations on that data set. A time_series object may be easily used to perform tasks like subsetting, plotting, sorting, taking statistics, interpolating between values, sanitizing data for bad entries, and more.

This use case below is an example of using weather data downloaded from [this NOAA website](http://gis.ncdc.noaa.gov/map/viewer/#app=cdo&cfg=cdo&theme=hourly&layers=1&node=gi). First reading the text data in as a `text_data` object ("tdo" for shorthand), then creating a time series, defining the time information, subsetting by day, and plotting graphs of all valid Temperature and Dewpoint values. Users should retype the code excerpt below into their preferred python interpreter one line at a time, while running the code at each step.

```python

    from dnppy import textio                        # imports the textio module for reading text data
    from dnppy.time_series import time_series       # imports the time_series class from time_series module


    filepath    = r"test_data\weather_dat.txt"      # define filepath with text data
    tdo         = textio.read_DS3505(filepath)      # build a "text data object" (tdo)

    ts = time_series('weather_data')                # initialize a time series named "weather_data"
    ts.from_tdo(tdo)                                # populate it with the contents of the tdo

    print ts.headers                                # view the headers of this time series

    timecol = "YR--MODAHRMN"                        # identify the column with time information in it
    fmt     = "%Y%m%d%H%M"                          # specify the format of strings in this column
    
    ts.define_time(timecol, fmt)                    # converts text data into datetimes
    ts.interogate()                                 # print a heads up summary of the time series
    
    ts.make_subsets("%d")                           # subset the data into daily chunks, no overlap
    ts.interogate()                                 # print a heads up summary of the time series

    ts.rename_header("TEMP","Temperature")          # give header more descriptive name
    ts.rename_header("DEWP","Dewpoint")             # give header more descriptive name
    
    jul21 = ts["2013-07-21"]                        # lets pull out the subset time_series for july 21st
    
    jul21.column_plot(["Temperature","Dewpoint"])   # Plot temperature and dewpoint data for jul21
    
    jul21.column_plot(["Temperature","Dewpoint"],   # Add a few nice labels to the plot
            title = "Temperature and Dewpoint",
            xlabel = "Date and Time",
            ylabel = "Degrees F")

    ts.make_subsets("%d", overlap_width = 1,        # re-subset the time series with 1 day overlap width
                    discard_old = True)             #   and discard the old subsets
    
    ts.interogate()                                 # print a heads up summary
    
    jul21 = ts["2013-07-21"]                        # pull out the new july 21st subset
    jul21.column_plot(["Temperature","Dewpoint"],   # plot the data again, save it this time
            title = "Temperature and Dewpoint",
            ylabel = "Degrees F",
            save_path = "test.png")
    
    ts.add_mono_time()                              # add monotonically increasing time value to each row
    ts.to_csv(r"test_data\weather_csv.txt")         # save this time_series dataset to a CSV.
    ts.from_csv(r"test_data\weather_csv.txt")       # reload this time_series from a CSV. note that the time
                                                    #   series must be re-subsetted as before, this information
                                                    #   was not preserved.
```

#### Function list