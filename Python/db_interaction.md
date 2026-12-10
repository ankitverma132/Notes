# **Database Interaction**

## What is database interaction?
Suppose a user sends this review to your FastAPI application:
{
  "text": "The laptop is good but battery backup is poor."
}

Your application:
1. Receives the review.
2. Sends it to Gemini for sentiment analysis.
3. Gets the sentiment and score.
4. Saves the review and result in a database.
5. Returns the result to the frontend.
Why save it? So you can retrieve previous reviews later, analyse customer feedback, or build reports.

## Import SQLite and connect to database
import sqlite3
conn = sqlite3.connect("shop.db")
cursor = conn.cursor()

print("database is ready")

What's happening?
- sqlite3 – Python's built-in database library.
- connect("shop.db") – Creates or connects to the database file.
- cursor() – Creates a cursor to execute SQL queries.
Think of conn as your database connection and cursor as the object that executes SQL.

## Create a table
cursor.execute("""
    CREATE TABLE IF NOT EXISTS reviews (
        id INTEGER PRIMARY KEY,
        text TEXT,
        label TEXT,
        score INTEGER
    )
""")
This creates a table named reviews.
Column	Meaning
id	Unique review ID
text	Customer review
label	Positive/negative/neutral
score	Rating from 1 to 5

IF NOT EXISTS means SQLite won't throw an error if the table already exists.

## Insert one record using execute()

cursor.execute(
    "INSERT INTO reviews (text, label, score) VALUES (?, ?, ?)",
    ("The biryani was amazing!", "positive", 5)
)

conn.commit()

## Insert multiple records using executemany()
more_reviews = [
    ("Delivery was very late and food was cold.", "negative", 1),
    ("Good taste, fair price.", "positive", 4),
    ("It was okay, nothing special.", "neutral", 3),
    ("App kept crashing during payment.", "negative", 2)
]

cursor.executemany(
    "INSERT INTO reviews (text, label, score) VALUES (?, ?, ?)",
    more_reviews
)

conn.commit()
What is executemany()?
It executes the same SQL query multiple times with different sets of values.

Conceptually, it does this:
cursor.execute(query, more_reviews[0])
cursor.execute(query, more_reviews[1])
cursor.execute(query, more_reviews[2])
cursor.execute(query, more_reviews[3])

But you don't have to write all those calls yourself.

Key difference
Method	        Usage
execute()	    Execute query with one set of values
executemany()	Execute query with multiple sets of values


## Retrieve all records using SELECT
Now let's read the data we saved.
cursor.execute("SELECT * FROM reviews")

results = cursor.fetchall()

for row in results:
    print(row)

Example output:
(1, 'The biryani was amazing!', 'positive', 5)
(2, 'Delivery was very late and food was cold.', 'negative', 1)
(3, 'Good taste, fair price.', 'positive', 4)
(4, 'It was okay, nothing special.', 'neutral', 3)
(5, 'App kept crashing during payment.', 'negative', 2)

Useful retrieval methods:
cursor.fetchone()   # Fetch one record
cursor.fetchmany(3) # Fetch next three records
cursor.fetchall()   # Fetch all remaining records

## Update a record
Suppose we want to change the score of the biryani review.
cursor.execute(
    "UPDATE reviews SET score = ? WHERE id = ?",
    (4, 1)
)

conn.commit()

## Delete a record
cursor.execute(
    "DELETE FROM reviews WHERE id = ?",
    (1,)
)

conn.commit()

## Close the connection
cursor.close()
conn.close()

## Complete code — run in one Jupyter cell
Here is the complete example combining everything:

import sqlite3

### 1. Connect to database
conn = sqlite3.connect("shop.db")
cursor = conn.cursor()

### 2. Create table
cursor.execute("""
    CREATE TABLE IF NOT EXISTS reviews (
        id INTEGER PRIMARY KEY,
        text TEXT,
        label TEXT,
        score INTEGER
    )
""")

### 3. Insert one record
cursor.execute(
    "INSERT INTO reviews (text, label, score) VALUES (?, ?, ?)",
    ("The biryani was amazing!", "positive", 5)
)

### 4. Insert multiple records
more_reviews = [
    ("Delivery was late.", "negative", 1),
    ("Good taste, fair price.", "positive", 4),
    ("It was okay.", "neutral", 3),
    ("App kept crashing.", "negative", 2)
]

cursor.executemany(
    "INSERT INTO reviews (text, label, score) VALUES (?, ?, ?)",
    more_reviews
)

### 5. Save changes
conn.commit()

### 6. Retrieve records
cursor.execute("SELECT * FROM reviews")

results = cursor.fetchall()

for row in results:
    print(row)

### 7. Close connection
cursor.close()
conn.close()

## Connect this learning to your GenAI project
Think about your sentiment-analysis application:
![alt text](image-10.png)

