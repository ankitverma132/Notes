# **Save & Load data from CSV**

## What is a CSV file?
CSV stands for Comma-Separated Values.

It stores tabular data in plain text format.

Example: employees.csv

Name,Age,Salary
Rahul,25,40000
Amit,28,50000
Priya,24,35000
Neha,27,60000

Each line represents a row, and commas separate the columns.

## Load CSV using pd.read_csv()
Suppose you have an employees.csv file.
import pandas as pd

df = pd.read_csv("employees.csv")

df

Output:
	Name	Age	Salary
0	Rahul	25	40000
1	Amit	28	50000
2	Priya	24	35000
3	Neha	27	60000
Explanation:
- pd.read_csv() reads a CSV file.
- It converts the data into a Pandas DataFrame.
- By default, the first row is treated as column headers.

## Save DataFrame into CSV using to_csv()
Let's create a DataFrame:
data = {
    "Name": ["Rahul", "Amit", "Priya"],
    "Age": [25, 28, 24],
    "Salary": [40000, 50000, 35000]
}

df = pd.DataFrame(data)

df.to_csv("employees.csv")

This creates employees.csv in your current working directory.

Important: index=False
By default, Pandas also saves the DataFrame index.

Without index=False, your CSV looks like:

,Name,Age,Salary
0,Rahul,25,40000
1,Amit,28,50000
2,Priya,24,35000

Usually, you don't need that extra index column.

Use:

df.to_csv("employees.csv", index=False)

Now the CSV looks like:

Name,Age,Salary
Rahul,25,40000
Amit,28,50000
Priya,24,35000

## Important parameters of read_csv()
Parameter	    Purpose
filepath	    File location
sep	            Column separator
header	        Which row contains column names
names	        Custom column names
index_col	    Set a column as index
usecols	        Read selected columns
nrows	        Read only a specific number of rows
skiprows	    Skip specific rows

## Read only selected columns:
df = pd.read_csv("employees.csv", usecols=["Name", "Salary"])

## Read only first two rows:
df = pd.read_csv("employees.csv", nrows=2)

## Read a CSV without headers:
df = pd.read_csv(
    "employees.csv",
    header=None,
    names=["Name", "Age", "Salary"]
)


## Important parameters of to_csv()
Parameter	Purpose
index	    Include or exclude row index
header	    Include or exclude column names
sep	        Choose separator
columns	    Save selected columns
mode	    File writing mode
encoding	Specify character encoding


Example:
df.to_csv(
    "employee_salary.csv",
    columns=["Name", "Salary"],
    index=False
)

## Useful CSV workflow
![alt text](image.png)

