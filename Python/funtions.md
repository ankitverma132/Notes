# **Functions**

What is a function?
A function is a reusable block of code designed to perform a specific task.

Suppose you want to add two numbers multiple times.

Without a function:
a = 10
b = 20
print(a + b)

x = 30
y = 40
print(x + y)

With a function:
def add(a, b):
    return a + b

print(add(10, 20))
print(add(30, 40))


Output:
30
70

## Lambda Functions
A lambda is a small anonymous function that can contain only one expression.

Normal function:
def square(num):    return num * num



Lambda equivalent:
square = lambda num: num * numprint(square(5))



Output:
25


## In Python, you can return multiple values from a single function. This is one of the useful features of Python.
def calculate(a, b):
    addition = a + b
    subtraction = a - b
    multiplication = a * b

    return addition, subtraction, multiplication

result = calculate(10, 5)

print(result)

(15, 5, 50)

### Notice that Python returns all three values together as a tuple.

Unpacking multiple return values
You can directly assign returned values to separate variables.
def calculate(a, b):   
    return a + b, a - b, a * b

add, sub, mul = calculate(10, 5)

print(add)
print(sub)
print(mul)


Output:
15
5
50


## What are Type Hints?
Type hints allow you to specify what type of data a variable, function parameter or return value is expected to have.

Python is dynamically typed, meaning you don't have to declare data types explicitly.

Without type hints:
def add(a, b):    
    return a + b
result = add(10, 20)



With type hints:
def add(a: int, b: int) -> int:    
    return a + b
result = add(10, 20)



Let's understand the syntax:
- a: int → Parameter a is expected to be an integer.
- b: int → Parameter b is expected to be an integer.
- -> int → Function is expected to return an integer.


## Python functions can accept a dynamic number of arguments. You don't need to define the number of parameters in advance.

Python provides two ways to do this:
1. *args – Dynamic positional arguments.
2. **kwargs – Dynamic keyword arguments.

1. Using *args
Suppose you want to create an addition function that accepts any number of numbers.

Without *args:
def add(a, b):    
    return a + b

add(10, 20)

This accepts only two arguments.

### With *args:
def add(*args):    
    total = 0    
    for num in args:        
        total += num    
        return total
print(add(10, 20))
print(add(10, 20, 30))
print(add(10, 20, 30, 40, 50))



Output:
30
60
150


How does it work?
- *args collects all positional arguments.
- Python stores them in a tuple.
- You can iterate over that tuple.
def display(*args):    print(args)    print(type(args))display(10, 20, 30)



Output:
(10, 20, 30)
<class 'tuple'>

### Using **kwargs
What if you want to pass a dynamic number of key-value arguments?

Use **kwargs.
def employee_details(**kwargs):    
    print(kwargs)
employee_details(    name="Ankit",    age=25,    city="Varanasi",    experience=6)

Output:
{
    'name': 'Ankit',
    'age': 25,
    'city': 'Varanasi',
    'experience': 6
}


Here, Python collects the keyword arguments into a dictionary.

You can iterate over them:
def employee_details(**kwargs):    
    for key, value in kwargs.items():        
        print(key, ":", value)

employee_details(name="Ankit", age=25, city="Varanasi")


## Named Arguments (Keyword Arguments) in Python.

Named arguments allow you to pass values to a function by explicitly specifying the parameter name instead of relying on the position of arguments.
1. Without named arguments (Positional)
def employee(name, age, city):    
    print(name, age, city)
employee("Ankit", 25, "Varanasi")



Output:
Ankit 25 Varanasi


Here, Python assigns values based on their position.
- First value → name
- Second value → age
- Third value → city
2. With named arguments (Keyword)
def employee(name, age, city):    
    print(name, age, city)
employee(name="Ankit", age=25, city="Varanasi")



Output:
Ankit 25 Varanasi


Here, we explicitly specify parameter names.

Big advantage: You can change the order.

employee(city="Varanasi", age=25, name="Ankit")

It still works!