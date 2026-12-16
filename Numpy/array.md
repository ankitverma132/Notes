# **Array**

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