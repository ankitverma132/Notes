# **Handling Date Values**

In AI/ML because datasets often contain dates such as customer registration dates, transaction dates, order dates and timestamps.

## Create a DataFrame with dates

import pandas as pd

data = {
    "Name": ["Ankit", "Rahul", "Amit", "Priya"],
    "Joining_Date": [
        "2022-05-10",
        "2023-08-15",
        "2021-01-20",
        "2024-03-12"
    ]
}

df = pd.DataFrame(data)

df

df.dtypes

## Convert string into datetime
df["Joining_Date"] = pd.to_datetime(df["Joining_Date"])


Now check:
df.dtypes


datetime64[ns]

Pandas now recognises this column as dates.

Why is this important? Because now you can extract years, months, days and perform date calculations.

## Extract year, month and day
Pandas provides the .dt accessor for datetime columns.

df["Year"] = df["Joining_Date"].dt.year
df["Month"] = df["Joining_Date"].dt.month
df["Day"] = df["Joining_Date"].dt.day

Other useful properties:

df["Joining_Date"].dt.day_name()
df["Joining_Date"].dt.month_name()
df["Joining_Date"].dt.dayofweek

- day_name() → Monday, Tuesday, etc.
- month_name() → January, February, etc.
- dayofweek → Monday = 0, Sunday = 6.

## Convert custom date formats
Suppose your dataset contains dates like 25-12-2026.
df["Date"] = pd.to_datetime(
    df["Date"],
    format="%d-%m-%Y"
)


Common format codes:

## Convert custom date formats
Suppose your dataset contains dates like 25-12-2026.
df["Date"] = pd.to_datetime(
    df["Date"],
    format="%d-%m-%Y"
)


Common format codes:
Code	Meaning	        Example
%d	    Day	            25
%m	    Month	        12
%Y	    4-digit year	2026
%y	    2-digit year	26
%H	    Hour (24-hour)	18
%M	    Minute	        30
%S	    Second	        45


## Filter records using dates
Suppose you want employees who joined after 2023.
df[df["Joining_Date"] > "2023-01-01"]


Between two dates:
df[
    (df["Joining_Date"] >= "2022-01-01") &
    (df["Joining_Date"] <= "2023-12-31")
]


You can also use:
df[df["Joining_Date"].between("2022-01-01", "2023-12-31")]

## Calculate difference between dates
Suppose you want to calculate how many days an employee has been working.
today = pd.Timestamp.today()

df["Days_Worked"] = (
    today - df["Joining_Date"]
).dt.days


You can also calculate differences in years approximately:
df["Years_Worked"] = (
    today - df["Joining_Date"]
).dt.days / 365.25


For exact completed calendar years, use date-aware logic rather than dividing by 365.25.


## Handle invalid or missing dates
Sometimes datasets contain invalid values.
df["Date"] = pd.to_datetime(
    df["Date"],
    errors="coerce"
)


errors="coerce" converts invalid dates into NaT (Not a Time).

Check missing dates:
df["Date"].isna()


Remove rows with missing dates:
df.dropna(subset=["Date"])

## Quick revision
### Operation	        Code
Convert to datetime	pd.to_datetime()
Extract year	    .dt.year
Extract month	    .dt.month
Extract day	        .dt.day
Day name	        .dt.day_name()
Month name	        .dt.month_name()
Filter dates	    "df[df[""Date""] > ""2025-01-01""]"
Date difference	    date1 - date2
Invalid dates	    "errors=""coerce"""
Missing dates	    NaT


## pd.to_datetime() & .dt.strftime()
Method	            Purpose	Result          type
pd.to_datetime()	Converts to datetime	datetime
.dt.strftime()	    Formats date as text	String

Name	Joining_Date	
Ankit	2022-05-10	
Rahul	2023-08-15	
Amit	2021-01-20	
Priya	2024-03-12	

df["Date"] = pd.to_datetime(
    df["Joining_Date"]
).dt.strftime("%d-%m-%Y")

Output
Name	Joining_Date	Date
Ankit	2022-05-10	10-05-2022
Rahul	2023-08-15	15-08-2023
Amit	2021-01-20	20-01-2021
Priya	2024-03-12	12-03-2024

## Timedelta
Timedelta in Pandas is used to represent the difference between two dates or times, or to add/subtract a duration from a date.

For example:
- Add 10 days to a date.
- Subtract 5 days from a date.
- Calculate the number of days between two dates.
- Find how long an employee has worked.

### Add days to a date
df["Joining_Date"] = pd.to_datetime(df["Joining_Date"])
df["After_30_Days"] = df["Joining_Date"] + pd.Timedelta(days=30)

Example:
Joining_Date	After_30_Days
2022-05-10	    2022-06-09
2023-08-15	    2023-09-14

### Subtract days from a date
df["Before_10_Days"] = df["Joining_Date"] - pd.Timedelta(days=10)

### Difference between two dates
Suppose you have an employee joining date and leaving date.
df["Joining_Date"] = pd.to_datetime(df["Joining_Date"])
df["Leaving_Date"] = pd.to_datetime(df["Leaving_Date"])

df["Duration"] = df["Leaving_Date"] - df["Joining_Date"]


Output will be something like:
120 days
450 days


The resulting column has a timedelta64[ns] dtype.