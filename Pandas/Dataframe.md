# **Dataframe**

A DataFrame is a 2-dimensional, tabular data structure in Pandas, consisting of rows and columns.

Think of it like:
- An Excel spreadsheet.
- A SQL database table.
- A table returned by a SQL query.

Example:
Index	Name	Age	Salary
0	    Rahul	25	40000
1	    Amit	28	50000
2	    Priya	24	35000
3	    Neha	27	60000
Here:
- Rows represent individual records.
- Columns represent attributes.
- Index identifies each row.
- Each column can have a different data type.

## Creating a DataFrame
Open your Jupyter Notebook and run:

import pandas as pd

data = {
    "Name": ["Rahul", "Amit", "Priya", "Neha"],
    "Age": [25, 28, 24, 27],
    "Salary": [40000, 50000, 35000, 60000]
}

df = pd.DataFrame(data)

df

    Name  Age  Salary
0  Rahul   25   40000
1   Amit   28   50000
2  Priya   24   35000
3   Neha   27   60000

Important: pd.DataFrame() is the constructor used to create a DataFrame.

## Creating a DataFrame from a list
You can also create a DataFrame using a list of lists.
data = [
    ["Rahul", 25, 40000],
    ["Amit", 28, 50000],
    ["Priya", 24, 35000]
]

df = pd.DataFrame(
    data,
    columns=["Name", "Age", "Salary"]
)

df
Here, columns defines the column names.

## Important DataFrame attributes
Let's use our df variable.
Attribute	Purpose
df.shape	Returns (rows, columns)
df.size	    Total number of elements
df.ndim	    Number of dimensions
df.columns	Column names
df.index	Row index
df.dtypes	Data type of each column
df.values	Returns underlying NumPy array

df.shape
df.size
df.ndim
df.columns
df.index
df.dtypes

df.shape

(3, 3)

## DataFrame vs NumPy Array
Feature	        NumPy Array	                Pandas DataFrame
Dimensions	    1D, 2D, 3D, etc.	        2D
Labels	        Usually numeric indexing	Named columns and row indexes
Data types	    Typically homogeneous	    Different types per column
Main purpose	Numerical computation	    Data analysis

## A few useful DataFrame methods
df.head()       # First 5 rows
df.tail()       # Last 5 rows
df.info()       # Structure and data types
df.describe()   # Statistical summary
df.sample(2)    # Random 2 rows

Note: describe() gives numerical statistics by default for numeric columns.

## df.columns
Used to get all column names of a DataFrame.
import pandas as pd

data = {
    "Name": ["Rahul", "Amit", "Priya"],
    "Age": [25, 28, 24],
    "Salary": [40000, 50000, 35000]
}

df = pd.DataFrame(data)

df.columns
Index(['Name', 'Age', 'Salary'], dtype='object')

df.columns.tolist()
['Name', 'Age', 'Salary']


## df.rename()
Used to rename existing row indexes or column names.

Syntax:
df.rename(columns={"old_name": "new_name"})


df.rename(columns={"Name": "Employee_Name"})

Output:
	Employee_Name	Age	Salary
0	Rahul	        25	40000
1	Amit	        28	50000
2	Priya	        24	35000
Important: By default, rename() returns a new DataFrame. It doesn't modify the original df.

To save the change:

df = df.rename(columns={"Name": "Employee_Name"})

df.rename(columns={"Name": "Employee_Name"}, inplace=True)

## Rename multiple columns
df.rename(columns={
    "Name": "Employee_Name",
    "Age": "Employee_Age",
    "Salary": "Monthly_Salary"
}, inplace=True)

## Replace all column names
df.columns = ["Employee_Name", "Age", "Salary"]

This replaces the entire column-name list, so the number of names must match the number of columns.

## Quick comparison
Operation	            Purpose
df.columns	            Get column names
df.columns.tolist()	    Get names as a list
df.rename(columns={})	Rename selected columns
df.rename(index={})	    Rename selected row indexes
df.columns = []	        Replace all column names


## df.describe() 
	    Age	        Salary
count	4.000000	4.000000
mean	26.000000	46250.000000
std	    1.825742	11086.778913
min	    24.000000	35000.000000
25%	    24.750000	38750.000000
50%	    26.000000	45000.000000
75%	    27.250000	52500.000000
max	    28.000000	60000.000000
