Some basic python syntax will be required by users wishing to use dnppy, and there are a few simple tips and tricks that aren't covered in many beginner python tutorials that we felt should be listed here.

#### Filepaths
A large number of dnppy functions use filepaths as inputs, and users on Windows systems are likely to encounter a problem with copy/paste filepaths from the explorer bar into code. This issue is that windows uses backslashes instead of forward slashes in its filepaths, and these backslashes are used to indicate special characters to python. For example `\t` is a "tab", and `\n` is a "new line". One fix is to manually replace the `\` characeters with `/` characters, but this can get time consuming and tedious. The quick lesson? Prefix your strings with a lower case `r`. So instead of 

```python
>>> filepath = "C:\Users\testuser\Desktop"
>>> print filepath
"C:\Users     estuser"
```
which has obviously interpreted our \t as a tab character, simply write

```python
>>> filepath = r"C:\Users\testuser\Desktop"
>>> print filepath
"C:\Users\testuser\Desktop"
```

This lower case "r" out front tells python to interpret the string as "raw" without special considerations.
####