# **Data Type In Python**

Pythoon is dynamically typed language and not strictly typed like Java.

### What are Data Types in Python?
A data type defines what kind of value a variable stores.

For example:
- 25 → Integer
- 25.5 → Float
- "Ankit" → String
- True → Boolean
Python automatically identifies the data type when you assign a value.

age = 25
salary = 75000.50
name = "Ankit"
is_developer = True

### Main Python Data Types

Python has several built-in data types. Let's understand them with examples.
A. Numeric Types
There are three numeric types.

1. Integer (int)

Stores whole numbers without decimal points.

age = 25
year = 2026
marks = -10

print(type(age))

<class 'int'>

2. Float (float)

Stores numbers with decimal points.
salary = 75000.50
height = 5.6
weight = 51.8
print(type(salary))



Output:
<class 'float'>


3. Complex (complex)

Stores complex numbers with real and imaginary parts.
x = 5 + 3j
print(type(x))



Output:
<class 'complex'>

You won't need complex numbers much in basic AI/ML programming, but you should know they exist.

B. String (str)
Used to store text.
name = "Ankit"
city = "Varanasi"
print(type(name))


Output:
<class 'str'>

You can use single quotes, double quotes or triple quotes.
a = 'Hello'
b = "Hello"
c = """Hello Python"""

Some useful string operations:
name = "Ankit Verma"
print(name.upper())
print(name.lower())
print(len(name))

Output:
ANKIT VERMA
ankit verma
11

C. Boolean (bool)
Stores only two values:
- True
- False
is_logged_in = Trueis_admin = Falseprint(type(is_logged_in))

Output:
<class 'bool'>

Commonly used in conditional statements.
age = 25
print(age > 18)

Output:
True

D. Sequence Types
These are particularly important in Python.

There are three major sequence types:

1. List (list)
- Stores multiple values.
- Ordered.
- Mutable (can be changed).
- Allows duplicate values.
fruits = ["Apple", "Banana", "Mango"]fruits.append("Orange")print(fruits)

Output:
['Apple', 'Banana', 'Mango', 'Orange']

Loop on list-
for variable in list:
    # code to execute

fruits = ["Apple", "Banana", "Mango", "Orange"]

for fruit in fruits:
    print(fruit)
Apple
Banana
Mango
Orange

2. Tuple (tuple)
- Stores multiple values.
- Ordered.
- Immutable (cannot be changed).
- Allows duplicates.

coordinates = (10, 20, 30)
print(coordinates)
print(type(coordinates))

The core difference between a list and a tuple in Python is mutability: lists are mutable (their elements can be changed, added, or removed after creation), while tuples are immutable (they cannot be modified once created).

3. Range (range)
Generates a sequence of numbers, commonly used in loops.
numbers = range(1, 6)
print(list(numbers))

Output:
[1, 2, 3, 4, 5]


E. Dictionary (dict)
Stores data in key-value pairs.

Very useful when working with JSON, APIs and structured data.
employee = {    "name": "Ankit",    "age": 25,    "salary": 75000}
print(employee["name"])

Output:
Ankit

Think of it like a Java HashMap.

A Python dictionary is mutable. You can add, update, or remove its key-value pairs after creation without creating a new object in memory.

F. Set (set)
Stores unique values and does not maintain a guaranteed insertion order.
numbers = {1, 2, 3, 3, 4, 4}print(numbers)



Output:
{1, 2, 3, 4}


Duplicates are automatically removed.
G. None (NoneType)
Represents the absence of a value.

Similar to null in Java or JavaScript.
result = Noneprint(type(result))



Output:
<class 'NoneType'>