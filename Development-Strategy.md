The workflow for contributing to this code base from within the DEVELOP program is generally as follows. Teams create small groups on github and fork the dnppy module, then add scripts and tools to a unique project folder within the "undeployed" folder. Towards the end of each term, the code in this folder is evaluated for applicability to the overall dnppy scope and functionality (see below). If found appropriate, it may be moved to the installation directory and merged back into the master dnppy branch. DEVELOP participants can read more about the process [here](http://www.devpedia.developexchange.com/dv/index.php?title=Dnppy#GitHub_for_DEVELOP)

***

#####Scope

This dnppy repository is meant to be an evolving codebase for use by DEVELOP participants as well as end users. All code should be directly relevant to DEVELOP projects. The structure is tailored for use in an ArcMap environment, and should minimize external dependencies outside the python modules shipped with ArcMap 10.3.1, which includes python 2.7 and the SciPy stack. However, since ArcMap also allows R scripts to be used as ArcMap tools ( at version 10.3.1), it may be appropriate to include R scripts within dnppy. General goals are as follows:

1. Enhance the experience of the DEVELOP participant
2. Provide useful tools for our projects end users
3. Provide useful tools for the geospatial community 

*** 

#####Key Functionality
1.	Make NASA data easier to find, download, and use in geospatial environment
2.	Make ancillary data sets, such as those provided by NOAA, easier to use in conjunction with NASA data products
3.	Build up flexible and robust software tools for data analysis to allow DEVELOP to handle increasingly complex projects over time
4.	Package suitable DEVELOP code for end users to easily deploy
5.	Preserve an educational context and decent help documentation
6.	Preserve the testing framework that has been implemented to ensure quality and reliability
7.	Keep an open but consistent framework for easy addition of new content