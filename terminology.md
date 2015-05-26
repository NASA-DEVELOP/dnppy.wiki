This wiki strives to use the correct terminology in every explanation, but sometimes that terminology can be a bit confusing. This page is to rectify that confusion by clarifying commonly used words with a "plain English" approach. 

***
#### Functions, Classes, Methods and Objects
A function *does* something, and typically has inputs and outputs. A class *is* something, and has attributes that describe it, as well as methods that dictate its behavior, and define how its attributes are manipulated. An object is a specific instance of a "class". For example, a class might be "fruit" that has a bunch of attributes like color, size, weight, ripeness, and price/per pound. An object might be "Watermelon" which is a specific instance of a "fruit" class. Each of the watermelons attributes would have values that describe a watermelon. A "fruit" may also have a method; functions that are very specific to the class. An example of a class method perhaps would be "ripen" which would adjust the fruits ripeness as a function of time.  Note that these principles are transferable to any other Object Oriented Programming (OOP) language, not just python. Below is example code on how each of these items are interacted with, using python syntax.

```python
    
  output     = a_function(args)   # call function on inputs, return outputs
  watermelon = fruit_class(args)  # creates a specific instance of a class
  watermelon.ripen(args)          # invokes ripen method on watermelon

  print watermelon.size           # view size attribute of watermelon
  print watermelon.ripeness       # view ripeness attribute of watermelon
```

And function, class, and method definitions would look something like this.
```python

# a function
def a_function(inputs):
    """ does something to these inputs to return these outputs """
    # do something
    return output

# a class declaration
class fruit_class:

    # A "magic" method, that creates the fruit_class instance
    def __init__(self, name, size, weight, price):
       """ dictates the initial attributes and arguments of the class """ 
        
       self.name     = name
       self.size     = size
       self.weight   = weight
       self.price    = price
       self.ripeness = 0

    # method
    def ripen(self, time):
        """  adds time to fruits ripeness value """
        self.ripeness = self.ripeness + time
        return
```

***

#### Magic Methods

Magic methods are special methods that allow custom classes to interact with python syntax in an almost "magical" way. They are always surrounded by double underscores, such as the very common`__init__` that you may have come across already. A great guide exists on the topic already, that can be found [here](http://www.rafekettler.com/magicmethods.html)

***

#### Keywords
Python keywords are all the short little words that have special meaning to python. These words can not be turned into variable names, as they are already reserved for the very specific function they serve in python. Keywords include things like "if, and, import, return, pass, def, class" and several others. [This tutorial](http://zetcode.com/lang/python/keywords/) has some really great examples on each keyword and how they are used.
***
#### Keyword Arguments

Keyword arguments are like local versions of python keywords, they have a very special meaning, but ONLY within a specific function or class. Unfinished
***

