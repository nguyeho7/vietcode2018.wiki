# Lesson 2
* String formatting, pretty printing, len(), concatenation, indexing, upper(), lower(), find() and other functions
* Unicode? Show them how to lookup unicodes and use them using \u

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
print(x[0]) # In programming, we commonly index from 0, so x[0] is the first letter T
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
* We encapsulate strings in "", so how do we write "" inside a string? We use escaping. By adding the \ sign, the quote sign loses it's power and becomes a regular character.
* Alternatively, use single quotes
```
x = "Petr rekl \"Ahoj.\""
y = 'Maria mu odpovedela "Cauky"'
```
* If you want to make a new line in python, you have to use a special combination of charaters, \n
* How would you print "\n"? Why, using escaping again! The escape character always modified the next character
```
print("\\n")
```

## Pretty printing
* Finally, we combine all this with the print function
* For print, you can insert a single string like this:
```
print("text")
```
* You can also insert a variable number of additional parameters and they all get printed with a space
* No need to convert the values!
```
print("text", 123, 85, "kg")
```

## Exercises
* Can you improve the print in your previous scripts using string building?

```python
vek = input("Kolik je ti let? ")
let_do_duchodu = 65 - int(vek)
odpoved = "Zbyva ti {} let do duchodu!".format(let_do_duchodu)
print(odpoved) 
```
* Write a script that reads the input of a user and tells him how many characters he wrote
* Don't build the output string using +

```python
vstup = input("Napis text ")
pocet_znaku = len(vstup)
odpoved = "Napsal jsi {} znaku!".format(pocet_znaku)
print(odpoved) 
```
* Write a script that asks for 3 names and uses them in one sentence of their choosing
* Note: we will improve this later with lists
```python
jmeno_1 = input("Napis prvni jmeno")
jmeno_2 = input("Napis druhe jmeno")
jmeno_3 = input("Napis treti jmeno")
odpoved = "{}, {} a {} se potkali v hospode a dali si pivo".format(jmeno_1, jmeno_2, jmeno_3)
print(odpoved) 
```
* READING exercise
* What is x[3]? 
* What is x[6]?
* What is x[5:8]?
```
x = "kaktus klobasa kolovratek krab"
```
* Write a script that yells back at you whatever you tell it. You will use upper()
```python
vstup = input("Co delas ")
odpoved = vstup.upper() + "!!!"
print(odpoved) 
```
* Draw a x-mas tree. Use a single print function and any string concatenation method you like
* Note, we will improve this using loops later on
```
x = '''
   *
  ***
 *****
*******
 *****
   *
'''
```
* Draw a 4 x 4 empty rectangle using string .format() and \n 
* Note, we will also improve this using loops later on
```
****
*  *
*  *
****
```
```
radek = "****"
sloupec = "*  *"
vysledek = "{}\n{}\n{}\n{}".format(radek, sloupec, sloupec, radek)
```
* print out "Alenka rekla: "Bez mi koupit rohliky, Honzo."" using single quotes AND escaping
```
print( "Alenka rekla: \"Bez mi koupit rohliky, Honzo.\"")
print( 'Alenka rekla: "Bez mi koupit rohliky, Honzo."')

```

## Notes
* Indexing needs to be practiced specifically.
* By adding string format and printing, people get confused by all the choice they suddenly have. Remind them to know *what type* their data is
* It is common to add the string.format() inside the print function, but maybe leave them separate this lesson, or explain them explicitly what happens