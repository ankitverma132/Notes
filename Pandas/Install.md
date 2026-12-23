# **Pandas Installation**

Pandas is a Python library used for data manipulation and analysis.

Customer	Rating	Feedback
Rahul	    5	Great service
Amit	    2	Poor experience
Priya	    4	Good product
Neha	    1	Very bad

You may want to:
- Read this file.
- Filter customers with ratings below 3.
- Calculate average ratings.
- Find missing values.
- Group feedback by rating.
- Clean and transform the data.
Pandas makes these operations easy.


## Pandas vs NumPy
NumPy	                        Pandas
Works mainly with arrays	    Works mainly with tabular data
Numerical computation	        Data manipulation and analysis
Usually uses numerical indices	Supports named rows and columns
ndarray	                        Series and DataFrame
Think of it this way:
- NumPy → working with arrays and mathematical operations.
- Pandas → working with structured data, like Excel sheets and SQL tables.


## Installation:

cd Pandas_practice

uv init

uv add notebook pandas

uv run jupyter notebook

import pandas as pd
import numpy as np

print(pd.__version__)
print(np.__version__)