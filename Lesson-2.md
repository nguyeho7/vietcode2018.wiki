# Lesson 2
* String formatting, pretty printing, len(), concatenation, indexing, upper(), lower() and other functions

## String
* Last lesson we mentioned variables and data types. Strings are very important, as they contain textual data
* We will first go through the functions and then go through indexing

### Functions and methods
* If we need the length of a string, we use len()
```
x = len("ahoj") # x = 4
```
* If we need to change the case of the string, we use upper() or lower()
```
x = "malym"
x_caps = x.upper() # explain why we don't call upper(x) here, light OO intro
print(x_caps)
x_zase_malym = x_caps.lower()
print(x_zase_malym)
```

### Indexing
* Sometimes we want to see one character or a series of characters in a string. We can access those using square brackets []

```
x = "Texty text"
print(x[0]) # In programming, we commonly index from 0, so x[0] is the first letter
```

```
# substrings
x = "Texty text"
x[1:3] # the first is exclusive, the second is inclusive, let them print their own variations
```

### String building
* The easiest is using concatenation
```
vaha = 40
vysledek = "vazis " + str(vaha) + "kilo" 
```
* this can get unreadable fast, but is commonly ok to use in scripts. We can use {} instead. The parameters in .format() get inserted into {}. We can further modify those
* String building is crucial in many programming languages!
```
vysledek = "vazis {} kilo".format(str(vaha))   
```
* Finally, we have C-style formatting, but I would not recommend it in python at all
```
"vazis %s kilo" % str(vaha)
```

## Escaping characters
* backslash

## Pretty printing
* Finally, we combine all this with the print function

## Exercises

## Notes