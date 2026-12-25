# **Filter Dataframe**

Filtering means selecting only those rows that satisfy a particular condition.

## Create a sample DataFrame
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

## Basic filtering using conditions
### A. Salary greater than 40,000
df[df["Salary"] > 40000]

Output: Amit, Neha and Raj.

How does it work?
df["Salary"] > 40000


This creates a Boolean Series:

0    False
1     True
2    False
3     True
4     True

## Filtering with multiple conditions
### AND operator (&)
Both conditions must be true.

Example: Employees from IT department whose salary is greater than 35,000.
df[(df["Department"] == "IT") & (df["Salary"] > 35000)]

### OR operator (|)
At least one condition must be true.

Example: Employees from IT or HR.
df[(df["Department"] == "IT") | (df["Department"] == "HR")]


### NOT operator (~)
Reverses the condition.

Example: Employees who are NOT from IT.
df[~(df["Department"] == "IT")]

### Filtering using isin()
Useful when checking multiple possible values.

Example: Employees from IT or HR.
df[df["Department"].isin(["IT", "HR"])]

This is cleaner than writing multiple OR conditions.

### Filtering using between()
Useful when checking a range.

Example: Employees whose salary is between 40,000 and 55,000.
df[df["Salary"].between(40000, 55000)]


By default, both endpoints are included.

### Filtering using str.contains()
Useful when searching text.

Example: Find employees whose name contains the letter a.
df[df["Name"].str.contains("a", case=False)]


- str provides string operations on a Series.
- contains() checks whether the text exists.
- case=False makes the search case-insensitive.

### Filtering using query()
Pandas also provides a more readable way to filter DataFrames.

Example:
df.query("Salary > 40000")


Multiple conditions:
df.query("Age > 25 and Salary > 40000")


Department filtering:
df.query("Department == 'IT'")


You can also use external Python variables with @:
min_salary = 40000

df.query("Salary > @min_salary")

### Filtering using where()
This works differently from normal filtering.

where() keeps values where the condition is true and replaces values where it is false with NaN by default.
df.where(df["Salary"] > 40000)


Output conceptually:
	Name	Age	Department	Salary
0	NaN	    NaN	    NaN	    NaN
1	Amit	28	    HR	    50000
2	NaN	    NaN	    NaN	    NaN
3	Neha	27	    Finance	60000
4	Raj	    30	    HR	    55000
If you want to remove rows that don't satisfy the condition:

If you want to remove rows that don't satisfy the condition:

df.where(df["Salary"] > 40000).dropna()

For ordinary row filtering, df[condition] is generally more convenient.

## Quick comparison
Method	                                Purpose
"df[df[""Age""] > 25]"	                Basic condition
df[(condition1) & (condition2)]	        AND
df[(condition1) \| (condition2)]	    OR
df[~condition]	                        NOT
"df[""Department""].isin([...])"	    Match multiple values
"df[""Salary""].between(40000, 55000)"	Range filtering
"df[""Name""].str.contains(""a"")"	    Text search
"df.query(""Age > 25"")"	            Query-based filtering
df.where(condition)	                    Keep shape, mask unmatched values


## other parameter

other specifies what value should replace the values that don't satisfy the condition.

Syntax:
df.where(condition, other=value)


Example:
df.where(df["Salary"] > 40000, other="Not Eligible")


Conceptually, the result is:
	Name	        Age	            Department	    Salary
0	Not Eligible	Not Eligible	Not Eligible	Not Eligible
1	Amit	        28	            HR	            50000
2	Not Eligible	Not Eligible	Not Eligible	Not Eligible
3	Neha	        27	            Finance	        60000
4	Raj	            30	            HR	            55000
Notice: where() applies the condition to the entire DataFrame, so it replaces every cell in the failing rows.

For a single column, use:
df["Salary"].where(df["Salary"] > 40000, other=0)

0        0
1    50000
2        0
3    60000
4    55000

