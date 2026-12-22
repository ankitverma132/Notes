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

Indexing means accessing specific elements, while slicing means extracting a portion of an array.

### Array indexing (1D)
Create an array:
import numpy as np

arr = np.array([10, 20, 30, 40, 50])

Access individual elements:
print(arr[0])  # 10
print(arr[2])  # 30
print(arr[4])  # 50

Negative indexing
You can also access elements from the end.

print(arr[-1])  # 50
print(arr[-2])  # 40
print(arr[-3])  # 30

- -1 = last element
- -2 = second last element

### Array slicing (1D)
Slicing extracts multiple elements from an array.

Syntax:
arr[start:stop:step]


Parameter	Meaning
start	Starting index (included)
stop	Ending index (excluded)
step	How many positions to jump

arr = np.array([10, 20, 30, 40, 50])

print(arr[1:4])

[20 30 40]

Why?
- Starts at index 1 → 20
- Stops before index 4 → 50 excluded
More slicing examples

print(arr[:3])    # [10 20 30]
print(arr[2:])    # [30 40 50]
print(arr[::2])   # [10 30 50]
print(arr[::-1])  # [50 40 30 20 10]

### Indexing in 2D arrays
Now let's create a matrix:
arr = np.array([
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
])

arr[row, column]

print(arr[0, 0])  # 10
print(arr[0, 2])  # 30
print(arr[1, 1])  # 50
print(arr[2, 2])  # 90

Remember: arr[row, column].

You can also use:

print(arr[1][1])  # 50

But arr[1, 1] is the preferred NumPy style.

### Slicing in 2D arrays
This is where it gets interesting.

Syntax:
arr[row_start:row_stop, col_start:col_stop]

Example 1: Get the first two rows.
print(arr[:2, :])


Output:
[[10 20 30]
 [40 50 60]]

Example 2: Get the first two columns.
print(arr[:, :2])


Output:
[[10 20]
 [40 50]
 [70 80]]

Example 3: Get the first two rows and last two columns.
print(arr[:2, 1:])


Output:
[[20 30]
 [50 60]]

Important: A colon : means select everything along that dimension.

### Modifying array elements
You can change values using indexing.
arr = np.array([10, 20, 30, 40, 50])

arr[0] = 100

print(arr)

Output:
[100 20 30 40 50]

### Important NumPy concept:
Slicing creates a view
This is worth understanding.

In NumPy, basic slicing generally returns a view of the original array, not an independent copy.
arr = np.array([10, 20, 30, 40, 50])

new_arr = arr[1:4]

new_arr[0] = 999

print(arr)
Output:
[10 999 30 40 50]


Why did the original array change?

Because new_arr is a view sharing the original array's data.

#### If you want an independent copy:
new_arr = arr[1:4].copy()


Now modifying new_arr won't change arr.

### Quick revision
Operation	            Code
First element	        arr[0]
Last element	        arr[-1]
First 3 elements	    arr[:3]
From index 2 onward	    arr[2:]
Every second element    arr[::2]
Reverse array	        arr[::-1]
2D element	            arr[1, 2]
First two rows	        arr[:2, :]
First two columns	    arr[:, :2]


### Slicing with steps:
arr[start : stop : step]

arr = np.array([10, 20, 30, 40, 50, 60])

print(arr[0:3:2])

[10 30]

Why?
- Index 0 → 10
- Index 1 → skipped
- Index 2 → 30
- Index 3 → excluded
Remember: arr[0:3:2] means start at 0, go until (but not including) 3, and take every 2nd element.

Same concept works in 2D and 3D arrays, but each axis has its own slice.

In a 2D array, arr[0:3:2] works on the rows (axis 0) because you haven't specified a column slice.

arr = np.array([
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90],
    [100, 110, 120]
])

print(arr[0:3:2])

[[10 20 30]
 [70 80 90]]

 Why?
- 0 → Start from row index 0.
- 3 → Stop before row index 3.
- 2 → Take every 2nd row.

What about columns?
Use a comma to specify both dimensions:

arr[0:3:2, 0:3:2]

Output:
[[10 30]
 [70 90]]


Here:
- 0:3:2 before comma → Select rows.
- 0:3:2 after comma → Select columns.

Golden rule for 2D arrays:
arr[row_slicing, column_slicing]

## Array Reshaping And Flattering
AI/ML, data often needs to be converted into a particular shape before passing it to a model.

### Array Reshaping and Flattening.

These are important because, in AI/ML, data often needs to be converted into a particular shape before passing it to a model.
1. Array Reshaping
Reshaping means changing the dimensions of an array without changing its actual elements.

For example, converting a 1D array into a 2D array.
import numpy as np

arr = np.array([1, 2, 3, 4, 5, 6])

new_arr = arr.reshape(2, 3)

print(new_arr)

Output:
[[1 2 3] [4 5 6]]


### Different reshape examples
arr = np.arange(1, 13)

1D to 2D
arr.reshape(3, 4)

1D to 3D
arr.reshape(2, 2, 3)

2D to another 2D shape
arr.reshape(4, 3)

Remember: the total number of elements must remain the same.

For example:
- 12 elements → (3, 4) valid.
- 12 elements → (2, 2, 3) valid.
- 12 elements → (3, 5) invalid.

### Using -1 in reshape
This is a very useful NumPy feature.

NumPy automatically calculates the dimension represented by -1.
arr = np.arange(1, 13)

arr.reshape(3, -1)


Output:
[[ 1  2  3  4]
 [ 5  6  7  8]
 [ 9 10 11 12]]


Why 4 columns?

Because there are 12 elements and you specified 3 rows.

12 / 3 = 4

You can also write:
arr.reshape(-1, 3)


Output: 4 rows and 3 columns.


### Array Flattening
Flattening is the opposite of reshaping into multiple dimensions.

It converts a multidimensional array into a 1D array.

arr = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

flat_arr = arr.flatten()

print(flat_arr)


Output:
[1 2 3 4 5 6]

### flatten() vs ravel()
Both convert an array into 1D, but there's an important difference.

#### flatten()

Returns an independent copy.
arr = np.array([[1, 2], [3, 4]])

flat = arr.flatten()

flat[0] = 100

print(arr)

[[1 2]
 [3 4]]

Original array remains unchanged.

#### ravel()

Returns a view whenever possible.

arr = np.array([[1, 2], [3, 4]])

flat = arr.ravel()

flat[0] = 100

print(arr)

[[100   2]
 [  3   4]]

Original array changes because both can share memory.

Method	    Result	                Original affected?
reshape()	Changes shape	        Usually shares memory
flatten()	1D copy	                No
ravel()	    1D view if possible	    Yes, if sharing memory


## Array Stacking & Splitting
These are two important operations:
- Stacking: Combining multiple arrays into one.
- Splitting: Dividing one array into multiple arrays.

### Array Stacking
Suppose we have two arrays:
import numpy as np

arr1 = np.array([1, 2, 3])
arr2 = np.array([4, 5, 6])

We want to combine them.

### np.concatenate()
Combines arrays along an existing axis.
result = np.concatenate((arr1, arr2))

print(result)

[1 2 3 4 5 6]

We can concatenate 2D arrays. In fact, np.concatenate() is commonly used for this.

The important thing is understanding the axis parameter.
Example: Two 2D arrays
import numpy as np

arr1 = np.array([
    [1, 2],
    [3, 4]
])

arr2 = np.array([
    [5, 6],
    [7, 8]
])
1. Concatenate with axis=0 (row-wise)
result = np.concatenate((arr1, arr2), axis=0)
print(result)

Output:
[[1 2]
 [3 4]
 [5 6]
 [7 8]]


4 rows × 2 columns
Both arrays are joined vertically.

2. Concatenate with axis=1 (column-wise)
result = np.concatenate((arr1, arr2), axis=1)
print(result)

Output:
[[1 2 5 6]
 [3 4 7 8]]


2 rows × 4 columns
Both arrays are joined horizontally.

3. What if we don't specify axis?
np.concatenate((arr1, arr2))


By default, axis=0 for multidimensional arrays.

### np.vstack()
Vertical stacking — places one array below another.
result = np.vstack((arr1, arr2))

print(result)


Output:
[[1 2 3]
 [4 5 6]]


### np.hstack()
Horizontal stacking — places arrays side by side.
result = np.hstack((arr1, arr2))

print(result)


Output:
[1 2 3 4 5 6]


For 1D arrays, hstack() gives a 1D result. Let's understand it better with 2D arrays:
arr1 = np.array([[1, 2], [3, 4]])
arr2 = np.array([[5, 6], [7, 8]])

result = np.hstack((arr1, arr2))

print(result)

Output:
[[1 2 5 6] [3 4 7 8]]



Remember this
Function	        Meaning
concatenate(axis=0)	Add rows
concatenate(axis=1)	Add columns
vstack()	        Vertical stacking
hstack()	        Horizontal stacking


### np.stack()
Creates a new axis while combining arrays.
arr1 = np.array([1, 2, 3])
arr2 = np.array([4, 5, 6])

result = np.stack((arr1, arr2), axis=0)
print(result)

Output:
[[1 2 3]
 [4 5 6]]

Now try axis=1:
result = np.stack((arr1, arr2), axis=1)
print(result)

Output:
[[1 4]
 [2 5]
 [3 6]]


Important difference:
- concatenate() joins along an existing axis.
- stack() creates a new axis.


### Array Splitting
Now let's do the opposite.

Suppose we have:
arr = np.array([10, 20, 30, 40, 50, 60])


### A. np.split()
Divides an array into equal-sized sections (when possible).
result = np.split(arr, 3)

print(result)

[array([10, 20]),
 array([30, 40]),
 array([50, 60])]

 Here, 3 means divide into 3 equal parts.

Note: If the array cannot be divided equally, np.split() raises a ValueError.


### np.array_split()
Unlike split(), it allows unequal-sized sections.
arr = np.array([10, 20, 30, 40, 50])

result = np.array_split(arr, 3)

print(result)

Output:
[array([10, 20]),
 array([30, 40]),
 array([50])]

### np.vsplit()
Splits a 2D array vertically (by rows).
arr = np.array([
    [1, 2],
    [3, 4],
    [5, 6],
    [7, 8]
])

result = np.vsplit(arr, 2)

print(result)

Output:
[array([[1, 2],
        [3, 4]]),

 array([[5, 6],
        [7, 8]])]

### np.hsplit()
Splits a 2D array horizontally (by columns).
arr = np.array([
    [1, 2, 3, 4],
    [5, 6, 7, 8]
])

result = np.hsplit(arr, 2)

print(result)

Output:
[array([[1, 2],
        [5, 6]]),

 array([[3, 4],
        [7, 8]])]


## Mathematical Operations on Array 
You can perform mathematical operations on entire arrays without writing loops.

### Basic arithmetic operations
Let's start with two arrays.
import numpy as np

arr1 = np.array([10, 20, 30, 40])
arr2 = np.array([2, 4, 5, 8])

Addition
arr1 + arr2


Output:
[12 24 35 48]


Subtraction
arr1 - arr2


Output:
[ 8 16 25 32]


Multiplication
arr1 * arr2


Output:
[ 20  80 150 320]


Division
arr1 / arr2


Output:
[5. 5. 6. 5.]


Notice that operations happen element by element.

### Operations with a scalar
You can also perform operations between an array and a single number.

arr = np.array([10, 20, 30, 40])

print(arr + 5)
print(arr - 5)
print(arr * 2)
print(arr / 10)

[15 25 35 45]
[ 5 15 25 35]
[20 40 60 80]
[1. 2. 3. 4.]

NumPy automatically applies the operation to every element.

This is called vectorization.

### Mathematical functions
NumPy provides many built-in mathematical functions.
arr = np.array([1, 4, 9, 16, 25])

np.sqrt(arr)       # Square root
np.square(arr)     # Square
np.exp(arr)        # Exponential
np.log(arr)        # Natural logarithm
np.abs(arr)        # Absolute value

arr = np.array([1, 4, 9, 16])

print(np.sqrt(arr))

[1. 2. 3. 4.]

### Aggregate mathematical operations
These operations calculate a single value from an array.

arr = np.array([10, 20, 30, 40, 50])

print(np.sum(arr))    # 150
print(np.mean(arr))   # 30.0
print(np.min(arr))    # 10
print(np.max(arr))    # 50
print(np.median(arr)) # 30.0
print(np.std(arr))    # Standard deviation
print(np.var(arr))    # Variance

These functions will become especially useful when we study statistics and machine learning.

### Mathematical operations on 2D arrays
Let's take a 2D array.

arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])

You can perform the same operations:
print(np.sum(arr))
print(np.mean(arr))
print(np.max(arr))

Output:
210
35.0
60

Understanding axis in mathematical operations
This is very important.

axis=0 → Operations column-wise

np.sum(arr, axis=0)

[50 70 90]

axis=1 → Operations row-wise

axis=1 → Operations row-wise
[ 60 150]

### Comparison operations
NumPy also allows you to compare arrays.

arr = np.array([10, 20, 30, 40])

print(arr > 20)

[False False True True]

Other examples:
arr == 20
arr != 20
arr < 30
arr >= 30

### np.dot()
np.dot() is used for dot product and matrix multiplication, depending on the dimensions of the arrays.

#### Dot product of 1D arrays

import numpy as np

arr1 = np.array([1, 2, 3])
arr2 = np.array([4, 5, 6])

result = np.dot(arr1, arr2)

print(result)

32


#### Dot product of 2D arrays (Matrix multiplication)

arr1 = np.array([
    [1, 2],
    [3, 4]
])

arr2 = np.array([
    [5, 6],
    [7, 8]
])

result = np.dot(arr1, arr2)

print(result)

[[19 22]
 [43 50]]

![alt text](image-1.png)

#### Why is this important in AI/ML?
Imagine a model predicting a house price using three features:
- Area
- Number of bedrooms
- Age of property
Each feature has a corresponding weight.

Prediction = X . W

The model multiplies input features by their weights and combines the results using a dot product.

This is one of the fundamental calculations behind neural networks.




### What is Transpose?
Transpose means converting rows into columns and columns into rows.

For example, consider this 2D array:

arr = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

arr.T

[[1 4]
 [2 5]
 [3 6]]

 ### Three ways to transpose

 arr.T
 np.transpose(arr)
 arr.transpose()

 #### Transpose on a 3D array
Transpose is also possible on 3D arrays.
arr = np.array([
    [[1, 2], [3, 4]],
    [[5, 6], [7, 8]]
])

print(arr.shape)
(2, 2, 2)

result = arr.transpose(1, 0, 2)

print(result.shape)
(2, 2, 2)

### Transpose vs Reshape
- Transpose changes the orientation of rows and columns.
- Reshape changes the arrangement of elements according to the requested dimensions.



## Statistical Functions
### Understanding the dataset
We'll use one array throughout this lesson.
import numpy as np

arr = np.array([10, 20, 30, 40, 50])

Imagine these are marks obtained by five students.

### Mean (Average)
Mean calculates the average of all values.


np.mean(arr)

30.0

### Median
Median is the middle value when data is arranged in ascending order.

np.median(arr)

30.0

What if we have an even number of values?

arr = np.array([10, 20, 30, 40])

np.median(arr)

25.0

### Standard Deviation (std)
Standard deviation measures how spread out values are from the mean.

arr = np.array([10, 20, 30, 40, 50])

np.std(arr)

14.1421...

Understanding it practically:

Consider two datasets:

arr1 = np.array([28, 29, 30, 31, 32])
arr2 = np.array([10, 20, 30, 40, 50])

print(np.std(arr1))
print(np.std(arr2))

- arr1 has a low standard deviation because values are close to the mean.
- arr2 has a higher standard deviation because values are more spread out.

### Variance (var)
Variance measures the average squared deviation from the mean.
np.var(arr)

200.0
Remember:
- Variance = squared spread.
- Standard deviation = spread in the original unit.
Note: NumPy uses population variance and standard deviation by default (ddof=0). For sample statistics, use ddof=1.

Variance is calculated by taking the average of the squared differences from the mean.

### Minimum and Maximum

arr = np.array([10, 20, 30, 40, 50])

print(np.min(arr))  # 10
print(np.max(arr))  # 50

print(np.argmin(arr))  # 0
print(np.argmax(arr))  # 4

### Percentile
Percentile tells us the value below which a given percentage of observations falls.
arr = np.array([10, 20, 30, 40, 50])

print(np.percentile(arr, 50))
print(np.percentile(arr, 75))
print(np.percentile(arr, 25))

Output:
30.0
40.0
20.0


- 25th percentile = Q1
- 50th percentile = Median (Q2)
- 75th percentile = Q3
Percentiles are useful for understanding data distribution and detecting potential outliers.

Percentile tells you the value below which a certain percentage of data falls.

For example, suppose 10 students scored:

marks = np.array([10, 20, 30, 40, 50, 60, 70, 80, 90, 100])

Now imagine I ask:

What is the 50th percentile?

It means: What is the mark below which approximately 50% of the observations fall?

The answer is 55.

Why?

The 50th percentile is the median. Here, the middle two values are 50 and 60.

#### Understand different percentiles
Using the same dataset:
Percentile	Meaning	                                    Value
25th	    25% of data falls at or below this value	32.5
50th	    50% of data falls at or below this value	55
75th	    75% of data falls at or below this value	77.5
100th	    Maximum value	                            100

### Statistical functions on 2D arrays
This is where the axis concept becomes important.
arr = np.array([
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
])

Without axis:
np.mean(arr)


Output: 50.0

Calculates the mean of all nine elements.

axis=0: Column-wise mean 
np.mean(arr, axis=0)

[40. 50. 60.]

axis=1: Row-wise mean
np.mean(arr, axis=1)


Output:
[20. 50. 80.]


The same axis logic works with sum(), std(), min(), max() and other statistical functions.

### Quick reference
Function	Purpose
np.mean()	Average
np.median()	Middle value
np.std()	Standard deviation
np.var()	Variance
np.min()	Minimum
np.max()	Maximum
np.percentile()	Percentile
np.quantile()	Quantile
np.argmin()	Index of minimum
np.argmax()	Index of maximum
np.sum()	Sum 


### np.array_equal()
np.array_equal() is used to check whether two NumPy arrays are exactly equal.

It returns a Boolean value: True or False.

import numpy as np

arr1 = np.array([10, 20, 30])
arr2 = np.array([10, 20, 30])

print(np.array_equal(arr1, arr2))

True


arr1 = np.array([10, 20, 30])
arr2 = np.array([10, 20, 40])

print(np.array_equal(arr1, arr2))

False

### Difference between == and np.array_equal()
Operation	                Result
arr1 == arr2	            Element-wise Boolean array
np.array_equal(arr1, arr2)	Single Boolean (True or False)



## Broadcasting 
It allows NumPy to perform operations on arrays of different shapes without manually resizing them.

Let's understand it step by step.
### Suppose you have an array and want to add 10 to every element.

import numpy as np

arr = np.array([10, 20, 30])

print(arr + 10)

[20 30 40]

Here, NumPy automatically broadcasts the scalar 10 across all elements.

Conceptually, it behaves like:

[10, 20, 30]
[10, 10, 10]
--------------
[20, 30, 40]

You don't need to manually create the second array.


### Broadcasting between two arrays
arr1 = np.array([10, 20, 30])
arr2 = np.array([1])

print(arr1 + arr2)

[11 21 31]

### Broadcasting with 2D arrays
This is where it gets interesting.
arr1 = np.array([
    [10, 20, 30],
    [40, 50, 60]
])

arr2 = np.array([1, 2, 3])

print(arr1 + arr2)

[[11 22 33]
 [41 52 63]]

 Why?

NumPy applies [1, 2, 3] to every row.

[[10, 20, 30]     [[1, 2, 3]
 [40, 50, 60]]  +  [1, 2, 3]]

### Broadcasting rules (important)
NumPy compares array shapes from right to left.

Two dimensions are compatible when:
1. They are equal.
2. One of them is 1.
3. One dimension is missing (treated as 1).


Array 1 shape	Array 2 shape	Compatible?
(2, 3)	        (3,)	        Yes
(2, 3)	        (2, 1)	        Yes
(2, 3)	        (2,)	        No
(3, 1)	        (1, 4)	        Yes
For example, (3, 1) and (1, 4) broadcast to (3, 4).

![alt text](image-2.png)


### Why is broadcasting useful in AI/ML?
Imagine you have 100 students' marks and want to add 5 bonus marks to everyone. 

marks = np.array([60, 70, 80, 90, 75])

final_marks = marks + 5

[65 75 85 95 80]

Similarly, in machine learning, broadcasting is used for:
- Adding bias to neural network outputs.
- Normalizing datasets.
- Scaling numerical values.
- Performing calculations across batches of data.

## Handling Nan in Numpy
### What is NaN?
NaN stands for Not a Number.

It represents a missing or undefined numerical value.

import numpy as np

arr = np.array([10, 20, np.nan, 40, 50])

print(arr)

[10. 20. nan 40. 50.]

Notice that NumPy converts the integers to floats because NaN is a floating-point value.

### Detect NaN values — np.isnan()
Use this to identify which elements are NaN.

arr = np.array([10, 20, np.nan, 40, np.nan])

print(np.isnan(arr))

[False False  True False  True]


Count missing values:
print(np.isnan(arr).sum())

2

### Remove NaN values — np.nan* and Boolean indexing
You can filter out missing values using Boolean indexing.

arr = np.array([10, 20, np.nan, 40, np.nan])

clean_arr = arr[~np.isnan(arr)]

print(clean_arr)

### Remove NaN values — np.nan* and Boolean indexing
You can filter out missing values using Boolean indexing.

arr = np.array([10, 20, np.nan, 40, np.nan])

clean_arr = arr[~np.isnan(arr)]

print(clean_arr)

[10. 20. 40.]

Here:
- np.isnan(arr) identifies NaN values.
- ~ reverses the Boolean result.
- arr[...] selects only the non-NaN elements.

### Calculate statistics while ignoring NaN
This is particularly useful in data analysis.

Consider:
arr = np.array([10, 20, np.nan, 40, 50])


Normal mean:
print(np.mean(arr))


Output:
nan


Why? Normal NumPy statistical operations generally propagate NaN.

Instead, use:
print(np.nanmean(arr))  # 30.0
print(np.nanmedian(arr)) # 30.0
print(np.nanmax(arr))    # 50.0
print(np.nanmin(arr))    # 10.0
print(np.nansum(arr))    # 120.0
print(np.nanstd(arr))    # 15.81...

The nan prefix means the function ignores NaN values.


### Replace NaN with another value
Suppose you want to replace missing values with zero.
arr = np.array([10, 20, np.nan, 40, np.nan])

arr[np.isnan(arr)] = 0

print(arr)

[10. 20.  0. 40.  0.]

You can also replace NaN with the mean:
arr = np.array([10, 20, np.nan, 40, 50])

mean_value = np.nanmean(arr)

arr[np.isnan(arr)] = mean_value

print(arr)

[10. 20. 30. 40. 50.]


### Important: NaN is not equal to itself

x = np.nan

print(x == x)              # False
print(np.isnan(x))         # True
print(np.array_equal(
    [np.nan], [np.nan]
))                         # False
print(np.array_equal(
    [np.nan], [np.nan],
    equal_nan=True
))                         # True

Always use np.isnan() to check for NaN rather than == np.nan.

###  Quick revision
Function	        Purpose
np.isnan(arr)	    Identify NaN
np.nanmean(arr)	    Mean ignoring NaN
np.nanmedian(arr)	Median ignoring NaN
np.nanmax(arr)	    Maximum ignoring NaN
np.nanmin(arr)	    Minimum ignoring NaN
np.nansum(arr)	    Sum ignoring NaN
np.nanstd(arr)	    Standard deviation ignoring NaN


### np.nan_to_num() is used to replace NaN and infinite values with finite numbers in a NumPy array.

It's especially useful when cleaning numerical datasets.
#### Basic example — Replace NaN with zero

import numpy as np

arr = np.array([10, 20, np.nan, 40, 50])

result = np.nan_to_num(arr)

print(result)

[10. 20.  0. 40. 50.]


#### Replace NaN with a custom value
Use the nan parameter.
arr = np.array([10, 20, np.nan, 40, 50])result = np.nan_to_num(arr, nan=999)print(result)


Output:
[ 10.  20. 999.  40.  50.]


Here, NaN is replaced with 999.


#### Handle positive and negative infinity
nan_to_num() can also handle infinity.
arr = np.array([10, np.nan, np.inf, -np.inf])

result = np.nan_to_num(
    arr,
    nan=0,
    posinf=100,
    neginf=-100
)

print(result)

Output:
[  10.    0.  100. -100.]


Parameter	Meaning
nan=0	    Replace NaN with 0
posinf=100	Replace positive infinity with 100
neginf=-100	Replace negative infinity with -100

If you don't specify infinity replacements, NumPy uses the largest and smallest finite values representable by the array's data type.

## Save & Load Arrays

This is useful because you don't want to recreate arrays every time you run your Python program. You can save them to files and load them whenever needed.

NumPy provides three important functions:
1. np.save() – Save an array.
2. np.load() – Load a saved array.
3. np.savez() – Save multiple arrays in one file.

### Save an array — np.save()
import numpy as np

arr = np.array([10, 20, 30, 40, 50])

np.save("my_array.npy", arr)

This creates a file called my_array.npy in your current working directory.

File created: my_array.npy

.npy is NumPy's binary file format. It stores the array's data, shape and data type.


### Load an array — np.load()
Now suppose you restart your Jupyter Notebook or Python program.

You can retrieve the saved array:
loaded_arr = np.load("my_array.npy")

print(loaded_arr)


Output:
[10 20 30 40 50]


You don't need to recreate the original array.

### Save a 2D array
The same functions work with multidimensional arrays.
arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])

np.save("matrix.npy", arr)

loaded_arr = np.load("matrix.npy")

print(loaded_arr)
print(loaded_arr.shape)

Output:

[[10 20 30]
 [40 50 60]]

(2, 3)

### Save multiple arrays — np.savez()
What if you want to save multiple arrays in one file?

Use np.savez().
arr1 = np.array([10, 20, 30])
arr2 = np.array([40, 50, 60])

np.savez("my_data.npz", first=arr1, second=arr2)

Load them:
data = np.load("my_data.npz")

print(data["first"])
print(data["second"])

[10 20 30]
[40 50 60]

data = np.load("my_data.npz")

print(data["first"])
print(data["second"])

[10 20 30]
[40 50 60]

### Save as CSV — np.savetxt() and np.loadtxt()
Sometimes you want to share array data with Excel or other applications.

For that, CSV is useful.

Save:

arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])

np.savetxt("data.csv", arr, delimiter=",", fmt="%d")

Load:

loaded_arr = np.loadtxt("data.csv", delimiter=",")

print(loaded_arr)

[[10. 20. 30.]
 [40. 50. 60.]]

 ## Quick comparison
Function	            Purpose	File format
np.save()	            Save one array	.npy
np.load()	            Load .npy or .npz	.npy / .npz
np.savez()	            Save multiple arrays	.npz
np.savez_compressed()	Save multiple arrays with compression	.npz
np.savetxt()	        Save array as text/CSV	.csv / .txt
np.loadtxt()	        Load text/CSV data	.csv / .txt