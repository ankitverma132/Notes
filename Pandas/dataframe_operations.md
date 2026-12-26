# **Data Frame Operations**

## Let's create a sample DataFrame

import pandas as pd

data = {
    "Name": ["Ankit", "Rahul", "Amit", "Priya"],
    "Age": [28, 25, 30, 26],
    "Salary": [50000, 40000, 60000, 45000],
    "Department": ["IT", "HR", "IT", "Finance"]
}

df = pd.DataFrame(data)

df

## Add a new column
Simply assign a value to a new column name.
df["City"] = ["Bangalore", "Delhi", "Mumbai", "Pune"]

df

df["Bonus"] = df["Salary"] * 0.10

You can use existing columns to calculate new columns.

## Update existing values
Update one particular cell:
df.loc[0, "Salary"] = 55000

Update multiple rows using a condition:

df.loc[df["Department"] == "IT", "Salary"] = 70000

This updates the salary of employees belonging to IT.

Update an entire column:
df["Department"] = df["Department"].replace("HR", "Human Resources")

### df.loc[len(df)] is commonly used to add a new row at the end of a DataFrame.

df.loc[len(df)] = ["Ankit", 28, 50000, "IT"]
- len(df) returns the number of rows.
- df.loc[] accesses a row using its index label.
- If that index label doesn't exist, Pandas creates a new row.

## Delete columns and rows
Delete a column:
df.drop(columns=["City"], inplace=True)


Delete multiple columns:
df.drop(columns=["Age", "Bonus"], inplace=True)


Delete a row using its index:
df.drop(index=1, inplace=True)


Delete multiple rows:
df.drop(index=[0, 2], inplace=True)


Remember: inplace=True modifies the original DataFrame.

Without it, drop() returns a new DataFrame.

### drop() uses the axis parameter to decide whether you want to delete a row or a column.
Understanding axis

Axis	Meaning	            What gets deleted
axis=0	Row direction	    Rows
axis=1	Column direction	Columns

Easy way to remember:
- axis=0 → Delete rows.
- axis=1 → Delete columns.

Delete a row using axis=0
df.drop(1, axis=0)


Deletes the row with index label 1.

Multiple rows:
df.drop([0, 2], axis=0)


Delete a column using axis=1
df.drop("Salary", axis=1)


Deletes the Salary column.

Multiple columns:
df.drop(["Age", "Salary"], axis=1)

## Sorting DataFrame
Sort by salary in ascending order:
df.sort_values(by="Salary")


Sort by salary in descending order:
df.sort_values(by="Salary", ascending=False)


Sort using multiple columns:
df.sort_values(
    by=["Department", "Salary"],
    ascending=[True, False]
)


First sorts by department alphabetically, then by salary from highest to lowest within each department.

## Reset index
After deleting rows, you might have index values like 0, 2, 3.

You can reset them:
df.reset_index(drop=True, inplace=True)


drop=True prevents the old index from becoming a new column.
