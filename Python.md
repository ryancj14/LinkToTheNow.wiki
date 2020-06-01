#### Strings
```python
astring = "Hello world!"
print("single quotes are ' '")
print(len(astring))
```
```
single quotes are ' '
12
```
***
#### Here are some basic argument specifiers you should know:
`%s` - String (or any object with a string representation, like numbers)

`%d` - Integers

`%f` - Floating point numbers

`%.<number of digits>f` - Floating point numbers with a fixed amount of digits to the right of the dot.

`%x/%X` - Integers in hex representation (lowercase/uppercase)

Example
```python
name = "Ryan"
age = 22
print("%s is %d years old." % (name, age))
```
```
Ryan is 22 years old.
```
***
#### Printing Conditions
```python
x = 2
print("x == 2 :",x == 2) # prints out True
print("x == 3 :",x == 3) # prints out False
print("x == 4 :",x == 4) # prints out True
```
```
x == 2 : True
x == 3 : False
x == 4 : False
```
***
#### If Statements 
**and** / **or**
```python
name = "Ryan"
age = 21
if name == "Ryan" and age < 22 or age > 22:
    print("Your name is Ryan, but you aren't 22. You're %d." % age)
```
```
Your name is Ryan, but you aren't 22. You're 21.
```
**in**
```python
name = "Luke"
brothers = ["Ryan","Luke","Matthew"]
if name in brothers:
    print("You are a Johnson boy.")
    print("Your name is %s." %name)
```
```
You are a Johnson boy.
Your name is Luke.
```
Python uses indentation to define code blocks, instead of brackets. The standard Python indentation is 4 spaces, although tabs and any other space size will work, as long as it is consistent. Notice that code blocks do not need any termination.

Here is an example for using Python's "if" statement using code blocks and using **is**:
```python
statement = False
another_statement = False
if statement is True:
    print(1)
elif another_statement is True: # else if
    print(2)
else:
    print(3)
```
```
3
```
***
#### For
```python
primes = [2, 3, 5, 7]
for prime in primes:
    print(prime)
```
```
2
3
5
7
```
#### While
```python
count = 0
while count < 5:
    print(count)
    count += 1
```
```
0
1
2
3
4
```
**break** / **continue**

break is used to exit a for loop or a while loop, whereas continue is used to skip the current block, and return to the "for" or "while" statement.

**else**

unlike languages like C, C++, and Java, we can use else for loops. When the loop condition of "for" or "while" statement fails then code part in "else" is executed. If break statement is executed inside for loop then the "else" part is skipped.
***
#### Functions
```python
def my_function():
    print("Hello From My Function!")

def my_function_with_args(username, greeting):
    print("Hello, %s, From My Function, I wish you %s"%(username, greeting))

def sum_two_numbers(a, b):
    return a + b

my_function()

my_function_with_args("Ryan", "a merry Christmas!")

x = sum_two_numbers(1,2)
print(x)
```
```
Hello From My Function!
Hello, Ryan, From My Function, I wish you a merry Christmas!
3
```
***
### Classes
```python
class Vehicle:
    name = ""
    kind = "car"
    color = ""
    value = 100.00
    def description(self):
        desc_str = "%s is a %s %s worth $%.2f." % (self.name, self.color, self.kind, self.value)
        return desc_str
    
car1 = Vehicle()
car2 = Vehicle()
car1.name = "Fer"
car1.kind = "convertible"
car1.color = "red"
car1.value = 60000.00
car2.name = "Jump"
car2.color = "blue"
car2.kind = "van"
car2.value = 10000.00

print(car1.description())
print(car2.description())
```
```
Fer is a red convertible worth $60000.00.
Jump is a blue van worth $10000.00.
```
***
### Self
self represents the instance of the class. By using the “self” keyword we can access the attributes and methods of the class in python. It binds the attributes with the given arguments.

The reason you need to use self. is because Python does not use the @ syntax to refer to instance attributes. Python decided to do methods in a way that makes the instance to which the method belongs be passed automatically, but not received automatically: the first parameter of methods is the instance the method is called on

Essentially, self should be in every method definition within a class. 

Self is a convention and not a real python keyword
self is a parameter in the function and the user can use another parameter name in place of it, but it is advisable to use self because it increase the readability of code.
***
