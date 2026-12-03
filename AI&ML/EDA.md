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

**What do we perform during EDA?**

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


C. Value count
Value Counts step is used to find how frequently each unique value appears in a particular column of a dataset.
Great for categorical columns.

It helps us understand the distribution of categorical data.

1. Example
Suppose we have a dataset of employees:
Employee	Department
A	        IT
B	        HR
C	        IT
D	        Finance
E	        IT
F	        HR

If we perform value counts on the Department column:
df['Department'].value_counts()

Output:
IT         3
HR         2
Finance    1

Why do we use Value Counts?
- Identify the most frequent category.
- Understand category distribution.
- Detect imbalanced data.
- Identify unexpected or invalid values.
- Find rare categories.

D. Missing value analysis:
Missing Value Analysis is the process of identifying and analyzing missing or null values in a dataset.

In simple words, we check whether any data is missing and decide how to handle it before training our Machine Learning model.

Suppose we have an employee dataset:
Name	Age	Salary	Department
Rahul	25	40000	IT
Amit		50000	HR
Priya	28		IT
John	30	60000	
Sara	26	45000	HR

Here:
- Age is missing for Amit.
- Salary is missing for Priya.
- Department is missing for John.

E. Visualizarion

Visualizations   Histograms → distribution of values  
Boxplots → outliers and spread  
Bar plots → comparisons of categories
Correlation heatmaps → linear relationships between numerical features  
Scatter plots → bivariate relationships 

Note: for this prerequisits are numpy and pandas.

F. Target value
Target Variable Exploration is the process of analyzing the target variable (dependent variable) that we want our Machine Learning model to predict.
How does your output(like 'charges' in your dataset) relate to other variables?

In simple words, we try to understand what we are predicting before training the ML model.
1. What is a Target Variable?
Suppose we have an employee dataset:
Age	Experience	Salary
25	2	30000
28	4	45000
32	7	65000
35	10	85000

If our objective is to predict employee salary:
- Age = Feature (Input)
- Experience = Feature (Input)
- Salary = Target Variable (Output)

![alt text](image-8.png)

Why do we explore the Target Variable?
We analyze the target variable to:
1. Understand its distribution.
2. Identify class imbalance.
3. Detect outliers.
4. Identify skewness.
5. Decide which ML algorithm or evaluation metrics may be appropriate.

EDA Importance:
You can’t clean or preprocess what you don’t understand.
It helps you identify mistakes, biases, or limitations in the data. 
It guides the direction of your data cleaning and feature engineering.
It gives your audience or stakeholders a “story” or overview of what the data is telling you.



**After EDA we do data cleaning:**

Data Cleaning is the process of identifying and fixing incorrect, incomplete, duplicate, inconsistent or irrelevant data in a dataset before using it for Machine Learning.

In simple words, raw data is often messy. Data cleaning makes it reliable and suitable for analysis and model training.

Why do we need Data Cleaning?
Suppose we have an employee dataset:
Name	Age	Salary	City
Rahul	25	40000	Delhi
Amit		50000	Delhi
Priya	28		    Mumbai
John	30	60000	delhi
Rahul	25	40000	Delhi

Problems:
- Missing values in Age and Salary.
- Duplicate employee record.
- Inconsistent city names (Delhi and delhi).
Data cleaning helps us fix these problems.


Strategies to handle:
Drop missing rows/columns (only if very few)   
Impute with:
    Mean/Median → for numerical data   
    Mode → for categorical data   
    Advanced: Linear regression, KNN, or interpolation (for future learning)

Ex : age with mean, salary with median & Gender with mode.

Major steps in Data Cleaning

A. Handle Missing Values
Identify missing values and decide how to handle them.
# Count missing valuesdf.isnull().sum()# Remove rows with missing valuesdf.dropna()# Fill missing values with mediandf['Age'] = df['Age'].fillna(df['Age'].median())


B. Remove Duplicate Records
Sometimes the same record appears multiple times.
# Find duplicate rowsdf.duplicated().sum()# Remove duplicate rowsdf = df.drop_duplicates()


C. Handle Inconsistent Data
Example: City names may have different formats.
df['City'] = df['City'].str.strip().str.title()

Output:
Before	After
delhi	Delhi
DELHI	Delhi
Delhi	Delhi
mumbai	Mumbai


D. Handle Incorrect Data Types
Sometimes numerical values are stored as strings.
# Convert Age to integer/numericdf['Age'] = pd.to_numeric(df['Age'], errors='coerce')

Here, invalid values become NaN and can be handled separately.

E. Handle Outliers
Outliers are unusually high or low values compared to the rest of the dataset.

Example:
Employee	Salary
A	40000
B	45000
C	50000
D	48000
E	900000

900000 might be an outlier.

One way to identify outliers is using the IQR method.
Q1 = df['Salary'].quantile(0.25)Q3 = df['Salary'].quantile(0.75)IQR = Q3 - Q1lower = Q1 - 1.5 * IQRupper = Q3 + 1.5 * IQRoutliers = df[    (df['Salary'] < lower) |    (df['Salary'] > upper)]

Use boxplots, IQR, or Z-score

Handle by:
Removing (if clearly wrong)
Capping (e.g., to 95th percentile)

Don't automatically delete outliers. First determine whether they are genuine observations or data errors.

F. Handle Invalid Values
Fixing logic or domain error.
Example:
Name	Age
Rahul	25
Amit	-5
Priya	28
John	200

Age -5 and 200 are suspicious.
df.loc[    (df['Age'] < 0) | (df['Age'] > 100),    'Age'] = None

The correct range depends on the dataset and business rules.

These things can be replaced with mean, median or mode.


Note: EDA tells you what's wrong. Data cleaning fixes it. Cleaning is not glamorous, but its 80% of the work in real-world projects.



# Data Preprocessing:
To prepare clean data so it can be analyzed or used in a machine learning model."
If Data Cleaning is about fixing mistakes,
Data Preprocessing is about transforming valid data into a usable format.

1. Encoding Categorical Variables
Convert text labels (like "male", "yes", "southeast") into numbers.

Two common methods:
Label Encoding (Ordinal):
Good for ordered categories like "Low", "Medium", "High"

One-Hot Encoding (Nominal):
For non-ordered categories like region

![alt text](image-9.png)

Label Encoding
Label Encoding converts each unique category into a numerical value (integer).

Example:

Original data:
City
Delhi
Mumbai
Bangalore
Delhi
Mumbai

After Label Encoding:
City	Encoded Value
Delhi	0
Mumbai	1
Bangalore	2
Delhi	0
Mumbai	1

Each unique category gets a unique number.
Python implementation
from sklearn.preprocessing 
import LabelEncoderle = LabelEncoder()df['City_encoded'] = le.fit_transform(df['City'])print(df)


When should we use Label Encoding?
- When encoding target labels in classification.
- When categories have a natural order, though ordinal encoding is generally more appropriate for ordered input features.
- When working with algorithms that can handle categorical values or category codes appropriately.
Important: For nominal input features such as City, assigning 0, 1, 2 can create an artificial sense of order. Some ML algorithms may interpret this as a numerical relationship.

One-Hot Encoding (Nominal Data)
First, understand what nominal data means.

Nominal data is categorical data where categories do not have any natural order or ranking.

Examples:
- City: Delhi, Mumbai, Bangalore
- Gender: Male, Female
- Color: Red, Blue, Green
- Department: IT, HR, Finance
For nominal data, One-Hot Encoding is generally preferred.

It creates a separate binary (0 or 1) column for every category.
Example
Original dataset:
City
Delhi
Mumbai
Bangalore
Delhi
Mumbai

After One-Hot Encoding:
Delhi	Mumbai	Bangalore
1	0	0
0	1	0
0	0	1
1	0	0
0	1	0

Here:
- Delhi = 1 means the city is Delhi.
- Mumbai = 1 means the city is Mumbai.
- Bangalore = 1 means the city is Bangalore.
There is no numerical ranking between the cities.
Python implementation using Pandas
import pandas as pddf = pd.get_dummies(    df,    columns=['City'],    dtype=int)print(df)



Python implementation using Scikit-learn
from sklearn.preprocessing import OneHotEncoderencoder = OneHotEncoder(    handle_unknown='ignore',    sparse_output=False)encoded = encoder.fit_transform(df[['City']])print(encoded)


2. Feature transforming
Feature Transformation (Log, Square root, etc.)
Used to handle skewed data, like right-skewed or left skewed data.

Feature Transformation is the process of changing the format, scale or distribution of existing features (columns) to make them more suitable for Machine Learning algorithms.

In simple words, we transform raw data into a format that helps ML algorithms learn patterns more effectively.

Why do we need Feature Transformation?
Suppose we have an employee dataset:
Age	Salary
25	30,000
28	50,000
32	80,000
35	1,00,000

Here:
- Age values range from 25 to 35.
- Salary values range from 30,000 to 1,00,000.
Salary has a much larger numerical scale than Age.

Some ML algorithms are sensitive to differences in feature scales. Salary could dominate distance calculations or optimization if we don't scale the features appropriately.

Feature transformation helps with:
- Bringing features to comparable scales.
- Handling skewed distributions.
- Improving numerical stability.
- Making certain algorithms learn more effectively.

Suppose we compare two employees:
- Employee A: Age 25, Experience 2
- Employee B: Age 28, Experience 4
Distance:
\[
d=\sqrt{(28-25)^2+(4-2)^2}
\]

\[
d=\sqrt{9+4}=\sqrt{13}
\]

Now imagine salary was also an input feature, with values ranging from 30,000 to 1,00,000.

The salary difference could be 20,000, while the age difference is only 3.

When squared and added in the distance calculation, salary could dominate the result.

This is the problem: the algorithm may give too much influence to features simply because their numerical values are larger.

3. Feature scaling
Feature Scaling (Normalization or Standardization)
Bring numerical values to the same scale — especially useful for distance-based algorithms.

Feature Scaling is a technique in Machine Learning used to bring numerical input features to a similar scale.

It prevents features with larger numerical ranges from disproportionately influencing algorithms that are sensitive to feature magnitude.

Let's understand it step by step.
1. Why do we need Feature Scaling?
Suppose we have an employee dataset:
Employee	Age	Salary
A	25	30,000
B	28	50,000
C	32	80,000
D	35	1,00,000

Notice:
- Age ranges from 25 to 35.
- Salary ranges from 30,000 to 1,00,000.
Salary has a much larger numerical range.

Suppose we use KNN (K-Nearest Neighbors). It calculates the distance between data points.

Because salary differences are numerically much larger, they can dominate the distance calculation.

Feature Scaling solves this problem by bringing both features to comparable scales.
![alt text](image-10.png)


## Standardization is one of the two most commonly used techniques in feature scaling (the other is Min-Max Scaling).

Let's understand it with an example.
1. What is Standardization?
Standardization transforms numerical features so that:
- Mean (average) becomes 0.
- Standard deviation becomes 1.