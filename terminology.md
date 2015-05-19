This wiki strives to use the correct terminology in every case, but sometimes that terminology can be a bit confusing for beginners. This page is to rectify that confusion by clarifying commonly used words with a "plain English" approach. 

##### Functions, Classes, Methods and Objects
A function *does* something, and typically has inputs and outputs. A class *is* something, and has attributes that describe it, as well as methods that dictate its behavior, and define how its attributes are manipulated. An object is a specific instance of a "class". For example, a class might be "fruit" that has a bunch of attributes like color, size, weight, ripeness, and price/per pound. An object might be "Watermelon" which is a specific instance of a "fruit" class. Each of the watermelons attributes would have values that describe a watermelon. A "fruit" may also have a method; functions that are very specific to the class. An example of a class method perhaps would be "ripen" which would adjust the fruits ripeness as a function of time. Below is example code on how each of these items are interacted with.

```python
    
    output     = a_function(input)        # function
    watermelon = fruit_class(arguments)   # creates a specific instance of a class
    watermelon.ripen(arguments)           # invokes a method defined by fruit_class on watermelon

    print watermelon.size                 # view the size attribute of watermelon
    print watermelon.ripeness             # view the ripeness attribute of watermelon
```

    