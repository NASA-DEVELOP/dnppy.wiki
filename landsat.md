Landsat imagery is a versatile dataset that finds many use cases in DEVELOP. The `landsat` module houses all landsat specific functions and is the go-to place for landsat based raster analysis.
***
#### Examples

#####Converting to Top-of-Atmosphere Reflectance

Raw Landsat data comes in a collection of tiff files that whose values (Digital Numbers) are on a 8-bit (Landsat 4, 5, and 7) or 16-bit (Landsat 8) scale. These tiffs often need to be converted to reflectance values, such that each pixel represents the proportion of radiation, scaled from 0 to 1, in that band's bandwidth that is reflected. Note that this includes atmospheric conditions that may be responsible for reflecting a portion of that radiation. Processing these data is now very easy in dnppy, as shown in the code below. First, import the landsat module from dnppy. Then, type in the command landsat.toa_reflectance_457 or landsat.toa_reflectance_8. The first parameter to fill out is the list of band numbers you wish to convert, which should be entered as [1,2,3,4,5,7] for example. The second parameter is the file path to the Landsat scene's metadata file, which ends in _MTL.txt. The last parameter, which is optional, is the directory you wish to deposit the output tiffs in. If left out, the output tiffs will be placed in the same folder as the input data. Now just close the parentheses and execute the command to convert the data.

    from dnppy import landsat
    
    band_nums = [1,2,3,4,5,7]
    meta_path = "C:\folder\LE70410362002335EDC00\LE70410362002335EDC00_MTL.txt"
    outdir = "C:\folder\output"

    landsat.toa_reflectance_457(band_nums, meta_path, outdir)

***
#### Function list

#####`atsat_bright_temp_8` 
Calculates At-Satellite Brightness Temperature in Kelvins for Landsat 8 TIRS data (bands 10 and 11).

#####`atsat_bright_temp_457`
Calculates At-Satellite Brightness Temperature in Kelvins for the Landsat 4, 5, or 7 TM/ETM+ thermal band (band 6).

#####`make_cloud_mask_8`
Creates a binary cloud mask tiff from the Landsat 8 quality assessment band (BQA).

#####`make_cloud_mask_457`
Creates a binary cloud mask tiff from Landsat 4, 5, or 7 Top-of-Atmosphere and At-Satellite Brightness Temperature data using the ACCA algorithm.

#####`apply_cloud_mask`
Removes clouds from band tiffs in a folder using the cloud mask created with _make_cloud_mask_8_ or _make_cloud_mask_457_.

#####`test_data`
Downloads a sample scene dataset for Landsat 4, 5, 7, or 8 from USGS EarthExplorer. You must be signed in for the download to start automatically.

#####`landsat_8_scene`
Downloads a Landsat 8 scene for a desired path/row and date from 
_Landsat on AWS_.
* https://aws.amazon.com/public-data-sets/landsat/

#####`landsat_8_series`
Downloads all Landsat 8 scenes for a desired path/row within the specified date range.

#####`grab_meta`
Pulls and stores individual attributes from a Landsat scene's metadata file.

#####`ndvi_8`
Calculates the Normalized Difference Vegetation Index from Landsat 8 Bands 4 and 5 Top-of-Atmosphere Reflectance tiffs.

#####`ndvi_457`
Calculates the Normalized Difference Vegetation Index from Landsat 4,5, or 7 Bands 3 and 4 Top-of-Atmosphere Reflectance tiffs.

#####`surface_reflectance`
Calculates surface reflectance for each Top-of-Atmosphere Reflectance band tiff in a folder. Requires DEM with matching resolution and cell alignment as well as Dew point value.

Resources:
* DEM:
   * NASA Shuttle Radar Topography Mission (SRTM):

     http://www2.jpl.nasa.gov/srtm/cbanddataproducts.html
      * SRTM version 2 has a 30m resolution, but contains some gaps
   * NASA Advanced Spaceborne Thermal Emission and Reflection Radiometer (ASTER)
      * Global Digital Elevation Model (GDEM):

        http://asterweb.jpl.nasa.gov/gdem.asp
   * USGS National Elevation Dataset (NED):
      * http://nationalmap.gov/elevation.html
      * downloadable in 30 meter resolution through The National Map Viewer

* Dew Point:
   * NOAA Daily Observational Data: Global Summary of the Day (GSOD) - GIS Data Locator
     http://gis.ncdc.noaa.gov/map/viewer/#app=clim&cfg=cdo&theme=daily&layers=0001&node=gis
      * Select a weather station within the Landsat scene's extent, follow the link, and enter the scene's acquisition date. This will output a text file, with dew point under DEWP.
      * More NOAA climatic data available at https://www.climate.gov/data/maps-and-data

#####`surface_temp_8`
Calculates surface temperature from Landsat 8 Top-of-Atmosphere Reflectance band 4 and 5 tiffs and unprocessed band 10 and 11 tiffs.

Requires:
* Path Radiance Constant: Default 0
* Narrowband Transmissivity Constant: Default 1
* Sky Radiance Constant: Default 0

*Note: entering the default values does not correct for atmospheric effects. Constants can be calculated using MODTRAN.

#####`surface_temp_457`
Calculates surface temperature from Landsat 4, 5, or 7 Top-of-Atmosphere Reflectance band 3 and 4 tiffs and the unprocessed band 6 tiff.

Requires:
* Path Radiance Constant: Default 0
* Narrowband Transmissivity Constant: Default 1
* Sky Radiance Constant: Default 0

*Note: entering the default values does not correct for atmospheric effects. Constants can be calculated using MODTRAN.

#####`toa_radiance_8`
Calculates Top of Atmosphere radiance (Watts/square meter*steradians*micrometers) from raw Landsat 8 OLI bands.

#####`toa_radiance_457`
Calculates Top of Atmosphere radiance (Watts/square meter*steradians*micrometers) from raw Landsat 4, 5, or 7 TM/ETM+ bands.

#####`toa_reflectance_8`
Converts raw Landsat 8 OLI bands from digital numbers to Top-of_Atmosphere Reflectance.

#####`toa_reflectance_457`
Converts raw Landsat 4, 5, or 7 TM/ETM+ bands from digital numbers to Top-of_Atmosphere Reflectance.