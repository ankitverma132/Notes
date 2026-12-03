# **Feature Engineering**

Creating new features or transforming existing ones to expose useful patterns that ML models can learn from.

Feature Engineering is the process of creating, modifying, or selecting input features (columns) from raw data to help a machine learning model make better predictions.

In simple words: We prepare the data in a way that helps the ML model understand it better.
1. Let's understand with an example
Suppose we have an employee dataset:
Age	Joining Year	Salary	Experience
25	2022	₹4 LPA	?
28	2019	₹7 LPA	?
32	2015	₹12 LPA	?

We can create a new feature called Experience:
\[
Experience = CurrentYear - JoiningYear
\]

If the current year is 2026:
Age	Joining Year	Salary	Experience
25	2022	₹4 LPA	4 years
28	2019	₹7 LPA	7 years
32	2015	₹12 LPA	11 years

We created a new feature from existing columns. That's feature engineering.