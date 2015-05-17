The `solar` module contains just one class definition, with many associated methods to perform a plethora of calculations based around the sun-earth relationship. It replicates the functionality of the NOAA calculator found [here](http://www.esrl.noaa.gov/gmd/grad/solcalc/calcdetails.html), including adjustments due to atmospheric refraction. Each method may be run independently as the user wishes, as each method will automatically invoke any other calculations that must be performed first, and it will not unnecessarily redo calculations that have already been completed.


A `solar` class object allows scalar or `numpy` array inputs for latitude and longitude values for per-pixel computation and improved accuracy when scene-center calculations are insufficient. The `solar` class is not yet capable of ingesting digital elevation models to calculate slope and aspect dependent parameters, but it is a planned addition.

***
#### Use cases

##### Compute all solar parameters
For a simple example, lets just assume we want to go ahead and calculate everything. The inputs for all solar calculations come down to space and time. More specifically, latitude and longitude coordinates and a precise time in standard GMT. For the example below, we are going to use 2015-May-15th at exactly noon local time, in Hampton Virginia USA. Note that while observing daylight savings time, the east coast observes EDT, which is GMT-4, watch out for mistakes with time zones!

```python
    from dnppy import solar
    
    lat         = 37                    # lat (N positive)
    lon         = -76.4                 # lon (E positive)
    datestamp   = "20150515-120000"     # date stamp
    fmt         = "%Y%m%d-%H%M%S"       # datestamp format
    tz          = -4                    # timezone (GMT/UTC) offset

    sc  = solar(lat, lon, datestamp, tz, fmt)
    sc.compute_all()
```
The code above successfully updates `solar` instance `sc` to have all the attributes supported by the class, and prints a summary with descriptive variable names, values, and units. If the `datestamp` and `fmt` variables are unfamiliar to you, you can read more about python [datetime objects](https://docs.python.org/2/library/datetime.html#datetime-objects) and [how to create them from strings with fmt syntax](https://docs.python.org/2/library/datetime.html#strftime-and-strptime-behavior). 

Once you master datetime objects, you will probably want to use them all the time (they are pretty great). Fortunately, you can simply input a datetime object in place of the `datestamp` variable in the code above, and omit the `fmt` variable entirely, such as:

```python
    from dnppy import solar
    from datetime import datetime

    lat     = 37
    lon     = -76.4 
    dt_obj  = datetime(2015,5,15,12,0,0)
    tz      = -4 

    sc  = solar(lat, lon, dt_obj, tz)
    sc.compute_all()
```

Lets say you aren't interested in anything except the solar elevation angle. After consulting `help(solar)` or the function list below, we see there is a method called `get_elevation`, and decide to invoke that instead of `compute_all()` and save it  in a new variable called `solar_elevation`. 

```python
    solar_elevation = sc.get_elevation()  # invoke method of solar instance "sc"
```

That's it! you can get any available attribute of a solar instance in exactly the same way!
***

#### Function list
All functions return values associated with the specific input set of latitude, longitude and longitude on earth and date-time.

#####`compute_all`
computes and prints ALL supported attributes of this solar instance, executing all methods. (a bit slow)

#####`get_app_long`
returns the apparent longitude of the sun

#####`get_azimuth`
returns the solar azimuth angle

#####`get_declination`
returns the solar declination angle

#####`get_earth_distance`
returns the distance between the sun and earth

#####`get_earth_eccent`
returns the precise eccentricity of earths orbit

#####`get_elevation`
returns solar elevation angle at reference datetime

#####`get_equation_of_time`
returns the equation of time in minutes

#####`get_geomean_anom`
returns the geometric mean anomaly of the sun

#####`get_geomean_long`
returns the geometric mean longitude of the sun

#####`get_hour_angle`
returns the hour angle

#####`get_hour_angle_sunrise`
returns the hour angle at sunrise on same day as input time

#####`get_inc_irradiance`
returns the actual incident solar irradiance

#####`get_norm_irradiance`
returns the incoming solar energy in w/m^2 to a surface normal to the sun

#####`get_oblique_corr`
returns oblique correction

#####`get_oblique_mean_elip`
returns the oblique mean eliptic of earth orbit

#####`get_rad_vector`
returns incident radiation vector to surface (AUs)

#####`get_right_ascension`
returns the suns right ascension angle

#####`get_solar_noon`
returns solar noon time (in LST)

#####`get_sun_eq_of_center`
returns the suns equation of center

#####`get_sunlight`
returns total amount of daily sunlight at input time in units of fractional days

#####`get_sunrise`
returns local time of sunrise on day of input time

#####`get_sunset`
returns local time of sunset on day of input time

#####`get_true_anom`
returns true anomaly of the sun

#####`get_true_long`
returns true longitude of the sun

#####`get_true_solar`
returns true solar time at input time

#####`get_zenith`
returns solar zenith angle

#####`summarize`
prints attribute list and corresponding values of solar instance