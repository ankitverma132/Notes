# **Classes & Objects in Python**

Classes and Objects are the foundation of Object-Oriented Programming (OOP) in Python. Since you know Java, you'll find this quite familiar. The concepts are almost the same, but Python syntax is simpler.
### 1. What is a class?
A class is a blueprint or template used to create objects.

For example, imagine an Employee class. Every employee has:
- Name
- Age
- Salary
And can perform actions like:
- Display details
- Calculate bonus

### 2. What is an object?
An object is an actual instance of a class.

Think of it this way:
Employee class

Blueprint

Name · Age · Salary

display_details()

Object 1
Ankit, 25

Object 2
Rahul, 28

Both objects are created from the same class but have different data.

### 3. Creating a class in Python
Let's write some code.
class Employee:    
    def display(self):        
    print("Employee details")



Here:
- class is the keyword to create a class.
- Employee is the class name.
- display() is a method.
- self refers to the current object.

### 4. Creating objects
class Employee:    
    def display(self):        
    print("Employee details")
    
emp1 = Employee()
emp2 = Employee()
emp1.display()
emp2.display()


Output:
Employee details
Employee details


Employee() creates a new object.

emp1 and emp2 are two different objects of the Employee class.



### Understanding __init__() constructor
This is an important concept.

__init__() is a special method that Python automatically calls when you create an object. It is commonly used to initialize object data.
class Employee:

    def __init__(self, name, age, salary):
        self.name = name
        self.age = age
        self.salary = salary

    def display(self):
        print(self.name)
        print(self.age)
        print(self.salary)


emp1 = Employee("Ankit", 25, 80000)

emp1.display()


Output:
Ankit
25
80000

Let's understand this:
Code	Meaning
__init__()	Constructor/initializer
self	Current object
self.name	Object's name attribute
self.age	Object's age attribute
self.salary	Object's salary attribute

Important: self.name belongs to the object, whereas name is the parameter passed to the constructor.

### Creating multiple objects
class Employee:

    def __init__(self, name, age):
        self.name = name
        self.age = age

    def display(self):
        print(f"Name: {self.name}, Age: {self.age}")


emp1 = Employee("Ankit", 25)
emp2 = Employee("Rahul", 28)
emp3 = Employee("Amit", 30)

emp1.display()
emp2.display()
emp3.display()

Output:
Name: Ankit, Age: 25
Name: Rahul, Age: 28
Name: Amit, Age: 30


## Pydantic classes

This is an important concept because Pydantic is heavily used in FastAPI and GenAI applications to validate data and define structured inputs and outputs.

### 1. What is Pydantic?
Pydantic is a Python library used for:
- Defining data structures using Python classes.
- Validating incoming data.
- Converting compatible data types.
- Ensuring data follows the expected structure.
Think of it as a way to define rules for the data your application accepts.

### 2. Install Pydantic
In your activated virtual environment, run this in your terminal:
pip install pydantic

### 3. Create a Pydantic class
Let's create an Employee model.

from pydantic import BaseModel

class Employee(BaseModel):
    name: str
    age: int
    salary: float
    is_active: bool

Here:
- BaseModel is the parent class provided by Pydantic.
- Employee is our custom class.
- name, age, salary, and is_active are fields.
- Type hints define the expected data types.

### Creating an object
emp1 = Employee(
    name="Ankit",
    age=25,
    salary=80000,
    is_active=True
)

print(emp1)

name='Ankit' age=25 salary=80000.0 is_active=True

### Data validation
This is where Pydantic becomes useful.

Suppose we pass invalid data:
emp1 = Employee(
    name="Ankit",
    age="hello",
    salary=80000,
    is_active=True
)

Pydantic raises a ValidationError because "hello" cannot be converted into an integer.

Unlike a normal Python class, Pydantic validates the data when creating the object.


### Adding validation rules
You can also define constraints.
from pydantic import BaseModel, Field

class Employee(BaseModel):
    name: str
    age: int = Field(gt=18)
    salary: float = Field(gt=0)

Here:
- gt=18 means age must be greater than 18.
- gt=0 means salary must be greater than zero.


7. Normal Python class vs Pydantic class
Feature	            Normal Python class	    Pydantic class
Define attributes	Yes	                    Yes
Constructor	        __init__()	            Provided by BaseModel
Type hints	        Yes	                    Yes
Automatic validation	No	                Yes
Data conversion	    No automatic conversion	Supports compatible conversion
Validation rules	Manual	                Built-in Field validators


### Important Pydantic methods
emp = Employee(
    name="Ankit",
    age=25,
    salary=80000
)

Method	Purpose
emp.model_dump()	Convert object into dictionary
emp.model_dump_json()	Convert object into JSON string
emp.model_validate(data)	Validate a dictionary against the model
emp.model_json_schema()	Generate JSON schema

Example:
emp.model_dump()



Output:
{
    'name': 'Ankit',
    'age': 25,
    'salary': 80000.0
}

### Use a normal Python class when you want to model behaviour. Use a Pydantic class when you want to model and validate structured data.

