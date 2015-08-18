### Welcome to the dnppy wiki!

**Warning! this wiki is depretiated! head over to the [documentation pages](https://nasa-develop.github.io/dnppy/index.html) for up to date content!**

Teams in the DEVELOP program increasingly find themselves using some level of programming to manipulate project data. Most of the time, this data manipulation is performed in Python. The DEVELOP Python package, referred to as “dnppy” (pronounced "done-py" as it uses Python to get the job done) was created to improve institutional knowledge retention, open the DEVELOP toolkit for public contributions and use, represent DEVELOP in the public domain, and put more power in the hands of new participants the first day the walk into the program. It is a social media, programming capacity building, and educational endeavor.

It is a collection of functions and classes that can be used in a building-block like approach to create geoprocessing scripts. [see terminology](https://github.com/nasa/dnppy/wiki/terminology). 

For more information about the NASA DEVELOP program and the projects teams conduct 
utilizing NASA Earth Observation Data for society please visit: http://develop.larc.nasa.gov/

***
### How to use this wiki
This wiki is intentionally kept brief. It lists a few pages of background reading in addition to modules and functions that can be found in dnppy and their intended use right from the sidebar. If you spot a function you want to know more about, use the python interface to view the codes internal help documentation.

For example, a user wishing to better understand the `project_resamp` function in the `raster` module can gain access to that information by opening up any python shell (such as IDLE) and using the following commands.

```python
    >>> from dnppy import raster
    >>> help(raster.project_resamp)
```

This method ensures users always have access the the most up to date help documentation, enforces a good internal documentation standard for new code, and is identical to the method with which users can find help documentation on all other python libraries.

Users wishing to use dnppy with little to no programming background are encouraged to check out some of the external resources, starting with this convincing [news article](http://www.thehelloworldprogram.com/python/why-python-should-be-the-first-programming-language-you-learn/), our list of [Python Gotchas](https://github.com/nasa/dnppy/wiki/python-gotchas), and our list of [terminology](https://github.com/nasa/dnppy/wiki/terminology).

* https://wiki.python.org/moin/BeginnersGuide
* http://www.codecademy.com/tracks/python

***
For novice programmers wanting to add new functions, meeting this help documentation standard is easy. Classes and functions you write only need a dosctring below your definition statement, enclosed with triple-double quotes. This text will automatically show up when a user requests help on the function, for example:

```python
    def multiply_by_two(some_input):
        """
        [Brief description] This function multiplies the input value by two!
 
        You can continue to write text for as many lines as you want, include 
        detailed descriptions  of inputs, outputs, and use cases for this 
        function or class defintion! All text in these quotes will be printed 
        when a user calls help(multiply_by_two).
        """

        some_input = float(some_input)
        some_output = some_input * 2

        return some_output
```