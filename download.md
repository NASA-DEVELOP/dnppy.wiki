The `download` module houses functions for query and retrieval of data from other places on the internet!
***
#### Examples

##### Fetching MODIS
Automated download or "fetching" can be helpful for bulk data retrieval, or for enabling software to pull the most up to date data at runtime. This module has a few fetch functions for different NASA data platforms and products.
As an example, the proper syntax for the `fetch_MODIS` function (writing to jwely's desktop) is

```python
    from dnppy import download

    product = "MYD11A1"                  # land surface temperature
    version = "041"                      # version 041
    tiles = ["h11v05", "h12v05"]         # two tiles of interest (SouthEast US)
    outdir = r"C:\Users\jwely\test"      # local path to save files
    years = ['2015']                     # years of interest
    j_days = range(0,90)                 # only first 90 days of 2015

    download.fetch_MODIS(product, version, tiles, outdir, years, j_days)
```

or, alternatively if we were just interested in downloading the entire year, we could set `j_days` keyword equal to `False`

```python
    download.fetch_MODIS(product, version, tiles, outdir, years, j_days = False)
```
The other fetching functions work similarly.

***
#### Function list
#####`download_filelist`
This function is used to download files from a text document containing a list of links, such as the one output from [NASA reverb echo](http://reverb.echo.nasa.gov/).

#####`download_url`
Downloads just a single url. Supports http and ftp download protocols with authentication.

#####`download_urls`
Batch version of `download_url`

#####`fetch_GPM`
Fetches GPM data via ftp server from http://pps.gsfc.nasa.gov/

#####`fetch_MODIS`
Fetches MODIS data from one of two servers(finds the data automatically). 
 - http://e4ftl01.cr.usgs.gov
 - ftp://n5eil01u.ecs.nsidc.org

#####`fetch_SRTM`
Fetches SRTM data from the server found [here](http://e4ftl01.cr.usgs.gov/SRTM/). Inputs lat/lon pairs. Automatically unzips them. [Read more about SRTM products.](https://lpdaac.usgs.gov/products/measures_products_table)

#####`fetch_TRMM`
Fetches TRMM precipitation data via ftp

#####`fetch_landsatWELD`
Fetches landsat WELD data products from [here](http://e4ftl01.cr.usgs.gov/WELD)

#####`fetch_Landsat8`
Fetches landsat 8 tiles in the desired date range with the desired path/row IDs from amazon web services.

#####`list_ftp`
Low level function to list file contents of an ftp server address. Used by fetching functions.

#####`list_http`
Low level function to list file contents of an http server address. Used by fetching functions.


