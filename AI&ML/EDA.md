**What is EDA?**

EDA stands for Exploratory Data Analysis.

It is the process of analysing and understanding a dataset before building a Machine Learning model.
Think of EDA as detective work, You're looking at your data with curiosity before building any models or doing fancy transformations.

The main purpose is to:
- Understand the data.
- Identify patterns and relationships.
- Find missing values.
- Detect duplicate records.
- Identify outliers.
- Understand the distribution of data.
- Decide what preprocessing is required.
In simple words:

EDA = Exploring your data before feeding it to a Machine Learning algorithm.

It's the step where you explore the data to:

Understand it
Discover patterns
Spot anomalies
Generate insights
And decide what to do next

**Lets see the steps involved in making a machine learning model.**
1 - Problem definition
2 - Data collection
3 - Exploratory Data Analysis (EDA)
4 - Data Preprocessing / Cleaning
5 - Feature Selection & Engineering
6 - Split the Dataset
7 - Model Selection.
8 - Model Training
9 - Model Evaluation
10 - Hyperparameter Tuning
11 - Model Testing / Validation 


Real-world example
Imagine you're building a house price prediction application.

You have collected this dataset:
Area (sq ft)	Bedrooms	Age	Price (₹ lakh)
800	            2	        5	40
1,000	        2	        3	50
1,200	        3	        4	60
1,500	        3	        8	75
2,000	        4	        2	100
1,100	        2	        5	Missing

Before training your model, you need to understand this data.
That's where EDA comes in.

What do we perform during EDA?

A. Understand the dataset(Viewing the data)
First, understand the structure of your data.
- head(), tail(), shape, info()
- What columns do I have? What type of data?

Questions:
- How many rows are present?
- How many columns?
- What are the column names?
- What are their data types?
For example:

import pandas as pd

df = pd.read_csv("house_prices.csv")

print(df.head())
print(df.shape)
print(df.info())
print(df.describe())

These commands help you understand the dataset.

Identify missing values:
Suppose some house prices are missing.
Area	Bedrooms	Price
800	    2	        40
1000	2	        50
1200	3	        Missing

We need to identify missing values.

print(df.isnull().sum())

Possible solutions:
- Remove records.
- Replace missing values with mean.
- Replace missing values with median.
- Use another suitable imputation technique.


B. Summary Statistics.
Summary statistics give you a numerical overview of your dataset.

- mean, median, mode, std, min, max, quartiles
- Helps understand spread & central tendency

For example, suppose you have house prices:

import pandas as pd

df = pd.read_csv("house_prices.csv")

print(df.describe())

Output:
Statistic	Price (₹ lakh)
count	    100
mean	    65
std	        15
min	        30
25%	        50
50% (median)62
75%	        80
max	        120

# Numerical summary
df.describe()

# Include categorical columns
df.describe(include='all')

# Check data types
df.info()

# Check missing values
df.isnull().sum()

# Check unique values
df.nunique()


Remember the distinction:
- describe() → What does my data look like statistically?
- info() → What is the structure of my data?
- isnull() → What data is missing?