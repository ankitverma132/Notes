# **Array**
An array in NumPy is a data structure that stores multiple values in an organized structure and allows you to perform mathematical operations on them efficiently.

## Create a 1D array
Use np.array().
arr = np.array([10, 20, 30, 40, 50])
print(arr)print(type(arr))

Output:
[10 20 30 40 50]
<class 'numpy.ndarray'>

ndarray means N-dimensional array.

## Create a 2D array
A 2D array is essentially an array containing multiple arrays.
arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])

print(arr)

Output:
[[10 20 30]
 [40 50 60]]

Think of it like a table with 2 rows and 3 columns.


## Create a 3D array
arr = np.array([
    [[1, 2], [3, 4]],
    [[5, 6], [7, 8]]
])

print(arr)

Think of it as multiple 2D matrices stacked together.



## Python list vs NumPy array
Python list:
numbers = [10, 20, 30, 40, 50]

NumPy array:
import numpy as np
numbers = np.array([10, 20, 30, 40, 50])

Both store multiple values, but NumPy arrays offer efficient numerical operations.

## Why are NumPy arrays useful?
Consider this:
import numpy as np
arr = np.array([10, 20, 30])
print(arr * 2)

Output:
[20 40 60]

NumPy multiplies every element by 2 without requiring you to write a loop.

With a normal Python list, numbers * 2 would repeat the list twice instead of multiplying each number.


## Important properties of an array
arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])

print(arr.ndim)   # 2
print(arr.shape)  # (2, 3)
print(arr.size)   # 6
print(arr.dtype)  # int64 (typically)

Property	Meaning
ndim	    Number of dimensions
shape	    Rows and columns
size	    Total elements
dtype	    Data type of elements

## NumPy array attributes
NumPy array attributes are properties that give us information about an array — its dimensions, shape, number of elements, data type, and more.

These are important because in ML you'll frequently need to understand the structure of your data before processing it.

### Create an array
import numpy as np

arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])

### Important NumPy array attributes
#### A. ndim — Number of dimensions

Tells you whether an array is 1D, 2D, 3D, etc.
print(arr.ndim)

Output:
2

#### B. shape — Structure of array
Returns the number of elements along each dimension.
print(arr.shape)

Output:
(2, 3)

Meaning:
- 2 rows
- 3 columns
For a 1D array with 5 elements, shape would be (5,).


#### C.size — Total number of elements
print(arr.size)

Output:
6

Calculation: 2 × 3 = 6 elements.


#### D. dtype — Data type of elements
print(arr.dtype)


Output (typically):
int64


It tells you what type of data the array stores.

Examples:
- int64 → integers
- float64 → decimal numbers
- bool → True/False


#### nbytes — Total memory occupied by array elements
print(arr.nbytes)
Output:
48

Calculation:
6 elements × 8 bytes = 48 bytes.


Quick comparison
Attribute	Meaning	        Output
ndim	    Dimensions	    2
shape	    Rows × columns	(2, 3)
size	    Total elements	6
dtype	    Data type	    int64
itemsize	Bytes per element	8
nbytes	    Total element memory	48

Note: Memory outputs above assume a typical 64-bit integer array.


## Array initialization
Array initialization means creating a NumPy array with predefined values instead of manually entering every element.

For example, sometimes you need:
- An array filled with zeros.
- An array filled with ones.
- A sequence of numbers.
- An array filled with a specific value.
- Random numbers for ML experiments.

### np.zeros() — Create an array of zeros
import numpy as nparr = np.zeros(5)print(arr)


Output:
[0. 0. 0. 0. 0.]


You can also create a 2D array:
arr = np.zeros((2, 3))

print(arr)

Output:
[[0. 0. 0.]
 [0. 0. 0.]]


(2, 3) means 2 rows and 3 columns.

### np.ones()
 — Create an array of ones
arr = np.ones(5)print(arr)


Output:
[1. 1. 1. 1. 1.]


2D example:
arr = np.ones((2, 3))


Output:
[[1. 1. 1.]
 [1. 1. 1.]]


### np.full()
 — Fill with a specific value
Suppose you want an array containing 7 everywhere.
arr = np.full(5, 7)

print(arr)


Output:
[7 7 7 7 7]


2D example:
arr = np.full((2, 3), 9)


Output:
[[9 9 9]
 [9 9 9]]


### np.arange()
— Generate a sequence of numbers
Similar to Python's range().

Syntax:
np.arange(start, stop, step)


Example:
arr = np.arange(1, 10)

print(arr)


Output:
[1 2 3 4 5 6 7 8 9]


With step:
arr = np.arange(2, 20, 2)

print(arr)


Output:
[ 2  4  6  8 10 12 14 16 18]


Remember: the stop value is excluded.



### np.linspace() 
— Generate evenly spaced numbers
This one is slightly different from arange().

Syntax:
np.linspace(start, stop, num)


Example:
arr = np.linspace(1, 10, 5)print(arr)


Output:
[ 1.    3.25  5.5   7.75 10.  ]


Here:
- Start = 1
- End = 10
- Number of values = 5
Unlike arange(), linspace() includes the endpoint by default.

### Difference between arange and linspace:
arange()	        linspace()
Specify step size	Specify number of values
Stop excluded	    Stop included by default
Example: 1, 3, 5, 7	Example: 1, 3.25, 5.5, 7.75, 10


### np.eye()
— Create an identity matrix
An identity matrix has 1s on its diagonal and 0s everywhere else.
arr = np.eye(3)print(arr)


Output:
[[1. 0. 0.]
 [0. 1. 0.]
 [0. 0. 1.]]


You'll encounter identity matrices when studying linear algebra.

### np.empty() 
— Create an uninitialized array
arr = np.empty(5)

print(arr)


It allocates memory without initializing the elements to a particular value.

The output may contain arbitrary values from previously used memory. Don't assume these are zeros.


### Quick revision
Method	        Purpose
np.zeros()	    Fill with zeros
np.ones()	    Fill with ones
np.full()	    Fill with a specific value
np.arange()	    Generate sequence using step
np.linspace()	Generate evenly spaced values
np.eye()	    Create identity matrix
np.empty()	    Allocate uninitialized array


### np.random.rand() 
— Random decimal values (0 to 1)
import numpy as np

arr = np.random.rand(5)

print(arr)

Example output:
[0.23 0.81 0.45 0.12 0.67]


Create a 2D array:
arr = np.random.rand(2, 3)
print(arr)


This creates 2 rows and 3 columns.


### np.random.randint() 
— Random integers
Syntax:
np.random.randint(low, high, size)


Example:
arr = np.random.randint(1, 100, size=5)

print(arr)


Example output:
[12 45 89 23 67]


Here:
- 1 = minimum (inclusive)
- 100 = maximum (exclusive)
- size=5 = generate 5 values
For a 2D array:
arr = np.random.randint(1, 100, size=(2, 3))


## Array Indexing and slicing

