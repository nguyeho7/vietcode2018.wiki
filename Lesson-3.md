# Lesson 3
* Lists, again len() and indexing, append, delete, pop
* Joining lists
* Strings, len(), concatenation, indexing, upper(), lower(), find()
## List
* Sometimes we want to have several variables. Instead of creating and naming 
each variable by hand, we can create a list. A list contains several values.
```
x1 = 1
x2 = 2
x3 = 3
my_list = [1,2,3] 
```
* We access the variables in the list using indexing just like in strings!
```
my_list = [1,2,3]
print(my_list[0]) # output first element of the list
print(my_list[2]) # output the third element of the list
```
* To add to a list, we can use either insert() with a position parameters, or append() to add to the end
```
my_list = []
my_list.append(1)
my_list.append(2)
my_list.append(3)
print(my_list)
my_list.insert(0,0) # add to beginning I think
print(my_list) 
```
* Just like strings (in fact, strings can in some languages be seen as a list of characters), you can use the len() function!
```
lecturers = ["Dacos", "Dagy"]
print("there are " + str(len(lecturers)) " lecturers")
```


# Exercise

* Write a script that first asks for one number n, then asks for n numbers from the user. Afterwards, it prints each number squared (multiplied by itself)

* What are lists good for? Make a list of your favourite meals, iterate through them using for and print their names

* Write a script that asks the user for their 6 favourite songs. Afterwards, it prints each song on a separate line.

* Write a script that first asks you for the number of students. Then you tell it each students' shoe size. The script should print out the average

# Notes
* People confuse lists and indexing a lot
* They shouldn't name their list "list"
* We should go through loops very carefully. 
* We can't assign while looping, try to *softly* explain why. (Concurrent write error)

# Hackaday
* Show examples of python scripts and apps that make your life easier