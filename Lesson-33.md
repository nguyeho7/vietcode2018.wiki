# Lesson 4
* Conditionals if, while, not
* Boolean algebra intro
* Nested conditions
* Indentation, function scope (VERY HARD)
* For any kind of logic or control flow, we need conditional statements. 
* control statements: break, continue

## Booleans
* **NOTE** Drawing a decision tree at this point helps a lot
* For conditionals, we work with the boolean data type, which is either True or False
* Note a boolean is a data type we can assign to a variable!
```
# Basic comparison operators
x = 3 # This is not equal! This is a declaration!
x > 3 # False
x >= 3 # True
x < 5  # True
x <= 2  # False
x == 3  # is x equal to three? Yes!
x != 4  # is x not equal to 4? Yes!
y = x != 4  # Evaluate x is not equal to 4, save the result to y
```
## Conditionals
* the basic conditional is if <expression>:
* If the logical expression is true, the if will run the indented commands. Otherwise nothing will happen
* We also have else. If the condition in the if evaluates to False, the else branch gets run. Either the code in the if section runs, or the code in the else section runs. Never both!
```
x = 4
if x == 4:
    print("this should be print out)
print("This should also be print out")
```

```
x = 4
if x == 4:
    print("this should be print out)
else:
    print("This should NOT be print out")
print("This should be print out again")
``` 
## Boolean algebra
* To combine conditions, we can use **and** and **or** operators
* To invert a truth value use **not**
* **NOTE** make truth value tables

## Nested conditions
* For more complex schemes, we can nest if statements in each other.
* It is often better to combine them into **and** statements, sometimes it is not possible
```
if x < 4:
    if x > 2:
        print("x is between 4 and 2")
# OR
if x < 4 and x > 2:
    print("x is between 4 and 2")
```

## Exercises
Upgrade your scripts from the first and second lesson.
* For the age calculator, test if their age is over 65 and output something different
* For the BMI calculator, do a quick check if people used meters instead of centimeters (the height should be over 100cm, for example)
* reading exercises
# Notes
* People often try to put the results of a function in a if statement
```
if x = input() < 3: 
```

```
if function() > 4:
```
Discourage that
* People also tend to insert too many statements into one if
```
if x > 4 and 5:
    <code>
```
Is semantically wrong, because x > 4 gets evaluated to 4 and then you compare True and 5.