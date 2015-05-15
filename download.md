The `download` module houses functions for query and retrieval of data from online.

#### Use cases


#### Function list
#####`download_filelist`
This function is used to download files from a text document containing a list of links, such as the one output from [NASA reverb echo](http://reverb.echo.nasa.gov/).

#####`download_url`
Downloads just a single url

#####`download_urls`
Batch version of `download_url`

#####`fetch_GPM`
Fetches GPM data via ftp server from http://pps.gsfc.nasa.gov/

#####`fetch_MODIS`
Fetches MODIS data from one of two servers(finds the data automatically). 
 - http://e4ftl01.cr.usgs.gov
 - ftp://n5eil01u.ecs.nsidc.org

#####`fetch_TRMM`
Fetches TRMM precipitation data via ftp

#####`fetch_landsatWELD`
Fetches landsat WELD data products from http server at http://e4ftl01.cr.usgs.gov/WELD

#####`list_ftp`
Low level function to list file contents of an ftp server address

#####`list_http`
Low level function to list file contents of an http server address


