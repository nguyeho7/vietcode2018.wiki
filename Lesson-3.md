# Lesson 3
* Lists, again len() and indexing, iterating using for loop, range, append, delete, pop
* Joining lists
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
## Iteration
* The main point of programming is to automate tasks. We want to print every value in a list
```
my_list = [1,2,3]
print(my_list[0])
print(my_list[1])
print(my_list[2])
```
* You can see this is not feasible longterm, so that's why we have control structures that repeat commands for us. The first one being a for loop
* The syntax is in the example
* val is a **variable** that contains the current value of my_list. The for command goes through "my_list, saves the value to val and let's you work with it
* This is the first time we use indenting. Only the indented code in a loop gets executed
```
my_list = [1,2,3]
for val in my_list:
    print(value)
```
* Now we can use a for loop to iterate through values in a list. We can also use them to repeat commands! For that we use the range() function (explain generators at this point?...)
```
for x in range(5): # x will contain 0 1 2 3 4 but we ignore it
    print("ahoj")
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