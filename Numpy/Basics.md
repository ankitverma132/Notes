# **Numpy Basics**

NumPy is a Python library used for numerical computing and working with data in the form of arrays.
NumPy stands for Numerical Python.

## Why do we need NumPy?
Imagine you have 1 million numbers and want to calculate their average, multiply each by 2, or perform mathematical operations.

Python has built-in lists, but NumPy arrays are generally much faster and more memory-efficient for large numerical datasets.

## Installing Numpy
Activate your existing virtual environment if you're using the standard venv:

source .venv/bin/activate

uv add notebook numpy

uv run jupyter notebook

![alt text](image.png)


## Importing Numpy:
import numpy as np
print(np.__version__)
2.5.5