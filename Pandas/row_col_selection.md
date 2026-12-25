# **Row & Column Selection**

## Create a sample DataFrame
We'll use the same employee dataset.
import pandas as pd

data = {
    "Name": ["Rahul", "Amit", "Priya", "Neha", "Raj"],
    "Age": [25, 28, 24, 27, 30],
    "Department": ["IT", "HR", "IT", "Finance", "HR"],
    "Salary": [40000, 50000, 35000, 60000, 55000]
}

df = pd.DataFrame(data)

df
Index	Name	Age	Department	Salary
0	    Rahul	25	IT	        40000
1	    Amit	28	HR	        50000
2	    Priya	24	IT	        35000
3	    Neha	27	Finance	    60000
4	    Raj	    30	HR	        55000


## Selecting columns
A. Select a single column
df["Name"]
0    Rahul
1     Amit
2    Priya
3     Neha
4      Raj
Name: Name, dtype: object


0    Rahul
1     Amit
2    Priya
3     Neha
4      Raj
Name: Name, dtype: object

You can also use:
df.Name


But df["Name"] is preferred because it works with column names containing spaces or special characters.

## Select multiple columns
Use a list of column names inside double brackets.
df[["Name", "Salary"]]


Output:
	Name	Salary
0	Rahul	40000
1	Amit	50000
2	Priya	35000
3	Neha	60000
4	Raj	    55000

Remember:
- df["Name"] → Series (1D)
- df[["Name"]] → DataFrame (2D)
- df[["Name", "Salary"]] → DataFrame (2D)

## Selecting rows using loc[]
loc[] selects rows using their index labels.

Syntax:
df.loc[row_label]


A. Select one row
df.loc[0]

Returns Rahul's record as a Series.

## Select multiple rows
df.loc[[0, 2, 4]]


Returns Rahul, Priya and Raj.

## Select a range of rows
df.loc[0:2]


Important
 loc includes the ending label.

So this returns rows 0, 1 and 2.

## Select specific rows and columns
df.loc[0:2, ["Name", "Salary"]]


This means:
- Rows 0 to 2.
- Only Name and Salary columns.

## Selecting rows using iloc[]
iloc[] selects rows and columns using integer positions.

Syntax:
df.iloc[row_position, column_position]

###  Select one row
df.iloc[0]


Returns the first row.

### Select multiple rows
df.iloc[[0, 2, 4]]


### Select a range
df.iloc[0:3]


Difference from loc
 iloc excludes the ending position.

This returns rows 0, 1 and 2.

### Select specific rows and columns
df.iloc[0:3, 0:2]


This selects:
- First 3 rows.
- First 2 columns (Name and Age).

## loc vs iloc
Feature	            loc[]	        iloc[]
Selection	        Index labels	Integer positions
Row selection	    Label	        Position
Column selection	Column name	    Column position
End of range	    Included	    Excluded

df.loc[20]   # Row with index label 20
df.iloc[1]   # Second row

## Selecting rows and columns together
This is where everything comes together.
df.loc[1:3, ["Name", "Department"]]


Selects rows 1, 2, 3 and two specified columns.
df.iloc[1:4, 0:3]

Selects rows at positions 1, 2, 3 and columns at positions 0, 1, 2.


## Quick reference
Requirement	        Code
Single column	    "df[""Name""]"
Multiple columns	"df[[""Name"", ""Salary""]]"
Single row	        df.loc[0]
Multiple rows	    df.loc[[0, 2]]
Row range	        df.loc[0:2]
First 3 rows	    df.iloc[0:3]
First 2 columns	    df.iloc[:, 0:2]

All rows, selected columns	"df.loc[:, [""Name"", ""Salary""]]"


## df.loc[df["Name"] == "xyz"]
Understand what's happening
- df["Name"] → selects the Name column.
- == "xyz" → checks which rows have the value xyz.
- df.loc[...] → selects rows where the condition is True.

import pandas as pd

df = pd.DataFrame({
    "Name": ["Rahul", "Amit", "xyz", "Neha"],
    "Age": [25, 28, 24, 27]
})

df.loc[df["Name"] == "xyz"]

Output:
	Name	Age
2	xyz	    24

