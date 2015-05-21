The `textio` module, read like "text I/O", is a repository of functions for reading specific text data formats as they are served up from their respective DAACs. Each of these functions is built to return a `text_data_object` with known structure for use in other modules such as `time_series`.

***
#### Examples

##### Using `ioconfig` objects
flag

##### Creating a new text reading function with `text_data` objects.
flag

##### Using a logfile
flag

***
#### Class list

#####`ioconfig`
This class in an extension of the `text_data` class, that is used to create configuration files for defining workspaces and tracking inputs/outputs for other large functional tasks.

#####`logfile`
This class is a simple definition for creating log textfiles for tracking a process or generating reports. It is easy to use, and its incorporation into a tool or process makes it easy for one person to troubleshoot someone elses issues simply by having a logfile

#####`text_data`
A text_data object is a very simple template structure for passing text data between other functions in dnppy. A large variety of text data formats exist, and each may require a different scripted approach to parsing into a format for input into other functions. `text_data` objects are used as a standard to make sure data manipulating functions can ingest data of previously unimagined formats. It consists of headers, and rows.
***
#### Function list

#####`read_csv`
The simplest of functions for creating a `text_data` object. It simply reads a delimited file of any text type data.

#####`read_DS3505`
A text reading function that returns a `text_data` object for weather data of the format downloaded from this source. [http://gis.ncdc.noaa.gov/map/viewer/#app=cdo]