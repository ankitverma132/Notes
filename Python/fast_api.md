# **Fast API**

## What is FastAPI?
FastAPI is a Python framework used to build REST APIs.

For example, suppose you build a chatbot application:
- React frontend sends a question.
- FastAPI receives the question.
- Python calls Gemini.
- Gemini generates an answer.
- FastAPI returns the answer to React.
This is similar to how you use Spring Boot as a backend.

## FastAPI vs Spring Boot
Spring Boot	    FastAPI
Java framework	Python framework
@RestController	@app.get() / @app.post()
@GetMapping	    @app.get()
@PostMapping	@app.post()
Java DTO	    Pydantic model
Embedded        Tomcat	ASGI server such as Uvicorn


## Install FastAPI
In your Jupyter Notebook:
%pip install fastapi uvicorn

## Create your first FastAPI application
Create a Python file named main.py.


from fastapi import FastAPI

### Create FastAPI application
app = FastAPI()

### GET API
@app.get("/")
def home():
    return {"message": "Hello from FastAPI"}

### Another GET API
@app.get("/users")
def get_users():
    return {
        "users": ["Ankit", "Rahul", "Amit"]
    }

Let's understand the code.

app = FastAPI()
Creates your FastAPI application.

@app.get("/")
Defines a GET endpoint. Similar to @GetMapping("/") in Spring Boot.

def home()
Function that executes when someone calls this endpoint.

return {...}
Returns a Python dictionary, which FastAPI automatically converts into a JSON response.


## Run your application
Open Mac Terminal in your project folder and execute:
python -m uvicorn main:app --reload

Meaning:
- main → Python filename (main.py).
- app → FastAPI application variable.
- --reload → Automatically restarts the server when code changes.
Your server will run at:

http://127.0.0.1:8000

## Now let's create a POST API
In real applications, we often send data from the frontend to the backend.

For example, a user sends their name and age.
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class User(BaseModel):
    name: str
    age: int

@app.post("/users")
def create_user(user: User):
    return {
        "message": "User created successfully",
        "user_name": user.name,
        "user_age": user.age
    }

Here is what's happening:
1. User is a Pydantic model.
2. FastAPI receives JSON in the request body.
3. Pydantic validates the incoming data.
4. FastAPI converts the data into a User object.
5. You access its fields using user.name and user.age.
Example request body:

{
    "name": "Ankit",
    "age": 28
}

## How FastAPI fits into GenAI
![alt text](image-8.png)

## Example:

from fastapi import FastAPI
from pydantic import BaseModel
from google import genai
from google.genai import types
from dotenv import load_dotenv

### Load environment variables
load_dotenv()

### Initialize Gemini
client = genai.Client()

### Initialize FastAPI
app = FastAPI()


### 1. Request model
class Review(BaseModel):
    text: str


### 2. Response model
class Sentiment(BaseModel):
    label: str
    score: int


### 3. POST API
@app.post("/sentiment")
def analyze_sentiment(review: Review):

    response = client.models.generate_content(
        model="gemini-3.5-flash",
        contents=(
            "Find the sentiment of this customer review. "
            "label must be 'positive', 'negative', or 'neutral'. "
            "score must be a number from 1 (very bad) to 5 (very good). "
            f"Review: {review.text}"
        ),
        config=types.GenerateContentConfig(
            response_mime_type="application/json",
            response_schema=Sentiment,
        ),
    )

    # response.parsed is already a Sentiment object
    return response.parsed

### Understand the code step by step

### A. Imports
from fastapi import FastAPI
from pydantic import BaseModel
from google import genai
from google.genai import types
from dotenv import load_dotenv

Library	    Purpose
FastAPI	    Creates REST APIs
Pydantic	Defines and validates data
genai	    Communicates with Gemini
types	    Configures Gemini response
dotenv	    Loads API key from .env

### Initialize the applications
load_dotenv()

client = genai.Client()

app = FastAPI()

- load_dotenv() loads your Gemini API key.
- genai.Client() initializes Gemini.
- FastAPI() creates your backend application.

### Define the request model
class Review(BaseModel):
    text: str

This tells FastAPI what input it expects.

For example, the frontend must send:
{
    "text": "The food was amazing!"
}

FastAPI converts this JSON into a Python object.

You can access the review using:
review.text

This is similar to receiving a DTO in Spring Boot.

### Define the response model
class Sentiment(BaseModel):
    label: str
    score: int

This defines the expected output structure.

For example:
{
    "label": "positive",
    "score": 5
}


Remember, this is the schema we expect Gemini to generate.

### Create the POST endpoint
@app.post("/sentiment")
def analyze_sentiment(review: Review):

Let's break it down:
- @app.post("/sentiment"): Creates a POST API endpoint.
- analyze_sentiment(): Function executed when API is called.
- review: Review: Accepts the request body and validates it against the Review model.
Your API URL will be:

http://127.0.0.1:8000/sentiment

### Call Gemini
response = client.models.generate_content(
    model="gemini-3.5-flash",
    contents=(...)
)


This sends your prompt to Gemini.

The prompt contains three instructions:
1. Identify the review sentiment.
2. Return only one of positive, negative or neutral.
3. Give a score from 1 to 5.
This part dynamically inserts the user's review:


f"Review: {review.text}"


### Structured output configuration
This is the most important part:
config=types.GenerateContentConfig(
    response_mime_type="application/json",
    response_schema=Sentiment,
)

Two things happen:
- response_mime_type: Requests a JSON response.
- response_schema: Tells Gemini the expected structure using the Sentiment Pydantic model.
So instead of receiving a normal paragraph, Gemini generates structured data.

### Return the response

return response.parsed


This is particularly interesting.
response.parsed gives you the parsed Pydantic object (when structured parsing succeeds).

FastAPI automatically serializes it into JSON and sends it to the API caller.
You don't need to manually write:

json.dumps(response.text)

### Understand the complete flow
    ![alt text](image-9.png)


### How to test this API
Run your server from the terminal:
python -m uvicorn main:app --reload

Open:

http://127.0.0.1:8000/docs

Find POST /sentiment, click Try it out, and enter:
{
    "text": "The product quality is excellent. I absolutely love it!"
}

Expected response:
{
    "label": "positive",
    "score": 5
}

The exact score is determined by Gemini.

### Important concepts to remember
Concept	        Responsibility
FastAPI	        Exposes the REST endpoint
Review	        Validates incoming request
Pydantic	    Defines data structure
Gemini	        Performs sentiment analysis
Sentiment	    Defines expected output
response.parsed	Gives structured Python object