# **Project: Customer Feedback Analyzer**

Input:

![alt text](image-11.png)

Output:
![alt text](image-12.png)

### Save report will save data to database.

![alt text](image-14.png)


### We will Use Virtual Environemt for this project.


## Install UV Package Manager:
curl -LsSf https://astral.sh/uv/install.sh | sh
uv --version


## uv init
Initialize your uv python environment.

![alt text](image-15.png)


## Business problem
Businesses receive hundreds or thousands of customer reviews.
Manually reading and categorising each review is time-consuming.

Our application automates this process.

Example input:
The food was delicious but delivery took over an hour.
Amazing taste and the order arrived hot and early.
Prices have gone up too much for the same small portion.

Expected output:
Customer review	                Sentiment	Score
Food delicious, delivery late	Negative	2
Amazing taste, arrived early	Positive	5
Prices too high	                Negative	2

Scores above are illustrative.

## Technology stack — what we installed
These are the dependencies we added using uv add.
Technology	        Purpose	                        Category
Python	            Core application language	    Language
uv	                Package and project management	Tool
FastAPI	            Backend REST APIs	            Framework
Uvicorn	            Runs FastAPI application	    ASGI server
Google GenAI SDK	Communicates with Gemini	    SDK
Gemini	            Sentiment analysis	            LLM
Pydantic	        Request/response validation and schemas	Library
SQLite	            Persistent data storage	        Database
python-dotenv	    Loads API keys from .env	    Library
Requests	        HTTP communication from frontend	Library
Streamlit	        Frontend user interface	        Framework

Important: SQLite is built into Python through sqlite3. We did not install it separately.

## What does each dependency do?
### 1. FastAPI

Provides REST endpoints:
- POST /analyze
- GET /reviews
- GET /
### 2. Uvicorn
Runs the FastAPI application locally.
uv run uvicorn backend.main:app --reload


### 3. Google GenAI SDK
Connects Python to Gemini:
client = genai.Client(api_key=api_key)

### 4. Pydantic
Defines the structure of incoming and outgoing data.
class Sentiment(BaseModel):    
label: str    
score: int

### 5. SQLite
Stores customer reviews and their sentiment results.

### 6. Streamlit
Provides the frontend where users paste reviews and click Analyze. This is planned for the next phase.


## High-level architecture
This is the architecture we are building.

![alt text](image-16.png)


## Component-level design
Let's understand the responsibilities of each file.

![alt text](image-17.png)

This separation is similar to the Controller → Service → Repository architecture you use in Java Spring Boot.

## End-to-end request flow
Let's take one API request and follow it through the system.

Step 1: User submits reviews

The frontend sends:
{
  "reviews": [
    "Food was amazing!",
    "Delivery was very late."
  ]
}

Step 2: FastAPI receives the request

Endpoint:
@app.post("/analyze")
def analyze_reviews(request: ReviewRequest):

Pydantic validates the incoming request.

Step 3: FastAPI invokes the service
sentiment = analyze_review(review_text)

Step 4: Gemini analyses the review

Gemini receives the prompt and generates structured output:
{
  "label": "positive",
  "score": 5
}

Step 5: Save the result
review_id = save_review(
    review_text,
    sentiment.label,
    sentiment.score
)

Step 6: Return the response

FastAPI returns:
{
  "results": [
    {
      "id": 1,
      "text": "Food was amazing!",
      "label": "positive",
      "score": 5
    }
  ],
  "total_reviews": 1
}

The frontend displays the result.
## API design
These are our planned and implemented endpoints.
Method	Endpoint	Purpose
GET	    /	        Health/basic API check
POST	/analyze	Analyse multiple reviews
GET	    /reviews	Retrieve historical reviews

## Database design
Currently, we have one table: reviews.
Table: reviews

Database: reviews.db
Column	Data type	Description
id	    INTEGER	    Primary key
text	TEXT	    Original review
label	TEXT	    Sentiment category
score	INTEGER	    Score between 1–5

## Deployment design — future production architecture
Currently we're running everything locally. If this becomes a production application, the architecture could evolve like this:

![alt text](image-18.png)

