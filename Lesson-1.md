# Lesson 1
* We should quickly touch variables and explain them properly, then speed through input and output (skip string formatting for lesson 2)
* Variables, data types, casting, input, output, arithmetic operators
* Ideally we would end with each student having a simple script that gets user input and outputs something
 
## Variables
To work with data, a computer needs to store the values somewhere accessible to a human as well. For that we use the '=' operator.
	Note that x = 3 doesn't mean "x is equal to 3", but "save the number 3 to the variable x" 	(Declarative vs imperative) 
	We can save constants, strings, but most importantly the results of functions. Note we have to read the text from right to left, as in f(x) "do this and save the result in x"
	People tend to want say "this is how the solution should look like" instead of "this is what you should do"

## Data types, casting
*NOTE: specify difference between float and integers*
In Python3 we have integers, float, strings, boolean, objects
Some things are automatically castable:
	int + float => float
Some are not:
	int + str => error
Some are dangerous
	int / int => int
We can cast types to different types using the following functions
int(), float(), str()

### Strings
concatenate, len, upper. Need way more time for that
zero indexing

## Input
The easiest way to get input from the user is input() function in python3. Note the data type is a string. Mention input sanitization.
More exercises here

## Output 
Print is a large chapter and might need a separate lesson. 
Common mistakes are during printing
I should mention print format, string concatenation. Need way more time

## Operators
Basic shit such as +, -, /, //, \*, \*\*, ==
What happens when we nest functions together


```python
def input_age():
    vek = input("Kolik je ti let? ")
    let_do_duchodu = 65 - int(vek)
    print("Zbyva ti " + str(let_do_duchodu) + " let do duchodu!")
```

```python
def calculate_bmi():
	vaha = float(input("Kolik vazis? (v kg)"))
	vyska = float(input("Kolik meris? (v metrech)"))
	bmi = vaha / vyska ** 2
```

# Notes
Add to list of required functions to each assignment
reading code exercise (What will happen)