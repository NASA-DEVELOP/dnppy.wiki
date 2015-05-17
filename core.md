The `core` module houses functions that assist in data formating, input sanitation, path manipulations, file naming, logical checks, etc for use in other functions within dnppy

***
#### Use cases

##### Listing files in a directory
Perhaps the function with the greatest utility in the core module is the `list_files` function, which can crawl through a directory, or entire tree of directories (recursive) and find files that match a certain criteria in a beginner friendly way. The syntax is as follows

```python
    from dnppy import core

    recursive   = True             # will find files directories subfolders
    directory   = r"C:\mydir"      # the directory that we would like to search
    contains    = ["this","that"]  # files must contain these strings
    not_contain = ["otherthing"]   # files must NOT contain these strings

    filelist = core.list_files(recursive, directory, contains, not_contain)
```
Note that both `contains` and `not_contain` may be either single strings, or lists of strings. This is a good way to filter down by NASA EOS product type, Landsat band index, or perhaps filter out some unwanted metadata files by file extension
***
#### Function list
#####`create_outname`
Quick function to generate unique output filenames for use in iterative functions. Use of the `create_outname` function is highly encouraged in new batch processing tools that create many output files from many input files.
#####`list_files`
Simple file searching function with "contains" and "does not contain" parameters
#####`check_module`
Checks availability of an external dependency and directs the user to obtain it if it isn't available.
#####`rename`
Renames a file
#####`move`
Moves a file to another directory
#####`exists`
Verifies that an input string leads to a real file or folder.
#####`del_empty_dirs`
Used to delete empty folders, useful for cleaning up temporary workspaces
#####`enf_list`
Used to sanitize inputs to many functions, enforces list formatting of its input, even if its one item.
#####`enf_filelist`
Sanitizes inputs to remove all string entries that do not lead to a real filepath
#####`enf_featlist`
Sanitizes inputs to remove all string entries that are not of a valid ".shp" extension