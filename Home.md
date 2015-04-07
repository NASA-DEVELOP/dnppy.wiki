### Welcome to the dnppy wiki!
Teams in the DEVELOP program increasingly find themselves using some level of programming to manipulate project data. Most of the time, this data manipulation is performed in Python. The DEVELOP Python package, referred to as “dnppy” was created to improve institutional knowledge retention, open the DEVELOP toolkit for public contributions and use, represent DEVELOP in the public domain, and put more power in the hands of new participants the first day the walk into the program. It is a joint social media and programming capacity building endeavor.

### how to use this wiki
NOTICE: DEVELOP participants intending to use dnppy and a git environment to manage their teams programming efforts or deliver products to project partners should refer to the internal dnppy DEVELOPedia page and log in with their credentials. The dnppy page can be accessed through the geoinformatics page.

This git wiki is intended for people intending to simply use the dnppy module to process data and learn how to code in a geospatial context.

##Development Strategy

#####Scope

This dnppy repository is meant to be an evolving codebase for use by DEVELOP participants as well as end users. All code should be directly relevant to DEVELOP projects. The structure is tailored for us in an ArcMap environment, and should minimize external dependencies outside the python modules shipped with ArcMap 10.3, which includes python 2.7 and the SciPy stack. However, since Arcmap also allows R scripts to be used as Arcmap tools, it may be appropriate to include R scripts within dnppy. General goals are as follows:

1. Enhance the experience of the DEVELOP participant
2. Provide useful tools for our projects end users
3. Provide useful tools for the geospatial community 

#####Methods

There are some best practices for coding python modules and scripts for use as Arcmap toolboxes, and every effort to adhere to them should be made. This includes using a distutils based distribution method so the dnppy module automatically gets placed in the Arcmap installed python directory so it loads effortlessly as a “native” toolbox. Additional details will be provided through GitHub examples here.

#####Key Functionality
1.	Make NASA data easier to find, download, and use in geospatial environment
2.	Make ancillary data sets such as those provided by NOAA easier to use in conjunction with NASA data products
3.	Build up flexible and robust software tools for data analysis to allow DEVELOP to handle increasingly complex projects over time
4.	Package suitable DEVELOP code for end users to easily deploy
5.	Preserve an educational context and decent help documentation
6.	Preserve the testing framework that’s been implemented to ensure quality and reliability
7.	Keep an open but consistent framework for easy addition of new content


