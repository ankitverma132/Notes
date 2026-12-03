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