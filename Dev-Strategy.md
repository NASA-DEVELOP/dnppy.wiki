#####Scope

This dnppy repository is meant to be an evolving codebase for use by DEVELOP participants as well as end users. All code should be directly relevant to DEVELOP projects. The structure is tailored for us in an ArcMap environment, and should minimize external dependencies outside the python modules shipped with ArcMap 10.3.0, which includes python 2.7 and the SciPy stack. However, since ArcMap also allows R scripts to be used as ArcMap tools ( at version 10.3.1), it may be appropriate to include R scripts within dnppy. General goals are as follows:

1. Enhance the experience of the DEVELOP participant
2. Provide useful tools for our projects end users
3. Provide useful tools for the geospatial community 

#####Methods

There are some best practices for coding python modules and scripts for use as ArcMap toolboxes, and every effort to adhere to them should be made. This includes using a distutils based distribution method so the dnppy module automatically gets placed in the ArcMap installed python directory so it loads effortlessly as a “native” toolbox. Additional details will be provided through GitHub examples here.

#####Key Functionality
1.	Make NASA data easier to find, download, and use in geospatial environment
2.	Make ancillary data sets, such as those provided by NOAA, easier to use in conjunction with NASA data products
3.	Build up flexible and robust software tools for data analysis to allow DEVELOP to handle increasingly complex projects over time
4.	Package suitable DEVELOP code for end users to easily deploy
5.	Preserve an educational context and decent help documentation
6.	Preserve the testing framework that has been implemented to ensure quality and reliability
7.	Keep an open but consistent framework for easy addition of new content