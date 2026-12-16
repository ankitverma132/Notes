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
Food delicious, delivery late	  Negative	2
Amazing taste, arrived early	  Positive	5
Prices too high	                Negative	2

Scores above are illustrative.

## Technology stack — what we installed
These are the dependencies we added using uv add.
Technology	        Purpose	                        Category
Python	            Core application language	      Language
uv	                Package and project management	Tool
FastAPI	            Backend REST APIs	              Framework
Uvicorn	            Runs FastAPI application	      ASGI server
Google GenAI SDK	Communicates with Gemini	        SDK
Gemini	            Sentiment analysis	            LLM
Pydantic	        Request/response validation and schemas	Library
SQLite	            Persistent data storage	        Database
python-dotenv	    Loads API keys from .env	        Library
Requests	        HTTP communication from frontend	Library
Streamlit	        Frontend user interface	          Framework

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
text	  TEXT	    Original review
label	  TEXT	    Sentiment category
score	  INTEGER	    Score between 1–5

## Deployment design — future production architecture
Currently we're running everything locally. If this becomes a production application, the architecture could evolve like this:

![alt text](image-18.png)



## Front End Changes:
![alt text](image-19.png)

### The important frontend concepts
Code/concept	    What it does
import            streamlit as st	Imports Streamlit
st.title()	      Displays page heading
st.text_area()	  Provides review input
st.button()	      Creates Analyze button
requests.post()	  Calls FastAPI
response.json()	  Converts API response into Python dictionary
st.success()	    Displays success message
st.error()	      Displays error message
st.metric()	      Displays dashboard metrics


### How the API call works
For example:
response = requests.post(
    "http://127.0.0.1:8000/analyze",
    json={"reviews": reviews}
)
This sends the reviews to your FastAPI backend.

Then:
data = response.json()

## Overall architecture
![alt text](image-20.png)

### How the frontend actually runs
You have two independent Python applications:
Application	Framework	Port
Backend	FastAPI + Uvicorn	8000

Frontend	Streamlit	8501
They run in separate terminal sessions.

Terminal 1 — Backend
uv run uvicorn backend.main:app --reload


Open: http://127.0.0.1:8000/docs

Terminal 2 — Frontend
uv run streamlit run frontend/app.py


Open: http://localhost:8501

Important: Streamlit is not running inside FastAPI. They are two separate processes running on your local machine.
- Uvicorn hosts your backend HTTP server.
- Streamlit starts its own server and renders the UI in your browser.
- Both processes can communicate because they are running on the same machine.

### How Streamlit executes your frontend code
This is an important concept.

Unlike React, where the browser executes JavaScript, in Streamlit your Python code executes on the server.

The browser displays the UI, while Streamlit's server executes the Python script.

Your execution flow:
1. You start streamlit run frontend/app.py.
2. Streamlit executes app.py from top to bottom.
3. It renders the title, text area and button.
4. You enter reviews and click Analyze.
5. Streamlit reruns the Python script.
6. The button condition becomes true.
7. Your Python code calls FastAPI.
8. The result is displayed in the browser.
One important detail: Streamlit reruns the script on user interactions. That's why st.session_state matters: it preserves selected data across reruns within the user's session.


### How frontend calls backend
This is the most important part of your integration.

Your frontend has:
API_URL = "http://127.0.0.1:8000"


This is the base URL of your FastAPI application.

Your backend exposes:
@app.post("/analyze")
def analyze_reviews(request: ReviewRequest):


So the complete API URL is:
http://127.0.0.1:8000/analyze


When you click the button, this code executes:
response = requests.post(
    f"{API_URL}/analyze",
    json={"reviews": reviews},
    timeout=120
)

Let's break it down:
Code	Meaning
requests.post()	Sends an HTTP POST request
"f""{API_URL}/analyze"""	Backend endpoint URL
json=...	Sends request body as JSON
timeout=120	Waits up to 120 seconds for the request
For example, the frontend sends this JSON:
{
  "reviews": [
    "Food was delicious",
    "Delivery was very late",
    "Service was excellent"
  ]
}


FastAPI receives it and validates it against:
class ReviewRequest(BaseModel):    reviews: list[str]


This is similar to sending a DTO from React to a Spring Boot REST controller.


### What happens inside the backend?
Once FastAPI receives the request:
1. ReviewRequest validates the incoming JSON.
2. /analyze endpoint receives the validated request.
3. It loops through each review.
4. analyze_review() calls Gemini.
5. Gemini returns sentiment and score.
6. save_review() saves the result in SQLite.
7. FastAPI prepares an AnalysisResponse.
8. FastAPI converts it into JSON and sends it back.

{
  "results": [
    {
      "id": 1,
      "text": "Food was delicious",
      "label": "positive",
      "score": 5
    },
    {
      "id": 2,
      "text": "Delivery was very late",
      "label": "negative",
      "score": 2
    }
  ],
  "total_reviews": 2
}

### How frontend receives and displays the response
Your frontend executes:
response.raise_for_status()
data = response.json()

- raise_for_status() checks whether the HTTP response indicates an error (4xx or 5xx).
- response.json() converts the returned JSON into a Python dictionary.
Then:
st.session_state["analysis_results"] = data


This stores the result in Streamlit session state so it survives subsequent script reruns.

Later:
if "analysis_results" in st.session_state:
    data = st.session_state["analysis_results"]
    results = data["results"]

Now the frontend has access to the backend response.

It calculates the counts:
positive = sum(
    1 for r in results if r["label"].lower() == "positive"
)
And renders the metrics:
col1.metric("Total Reviews", data["total_reviews"])
col2.metric("Positive", positive)
col3.metric("Negative", negative)
col4.metric("Neutral", neutral)

Finally, it loops over the individual results and displays each review with its sentiment and score.

### How this compares with your Java + React experience
This is a useful way to connect the architecture to what you already know.
Your current project	Java + React equivalent
Streamlit	                React frontend
requests.post()	          Axios / Fetch
FastAPI	                  Spring Boot
Pydantic ReviewRequest	  Request DTO
"@app.post(""/analyze"")"	"@PostMapping(""/analyze"")"
sentiment_service.py	    Service layer
database.py	              Repository / DAO layer
SQLite	                  Database
st.session_state	        Roughly similar to client-side state management

## Adding review history functionality
Our backend already has the GET /reviews endpoint and SQLite retrieval logic.

response = requests.get(
    f"{API_URL}/reviews",
    timeout=30
)

Previously, you used requests.post() to send reviews to the backend.

Now you're using requests.get() to retrieve existing reviews.

Operation	                HTTP method	Endpoint
Analyze and save reviews	POST	      /analyze
Retrieve saved reviews	  GET	        /reviews

One architectural point: The frontend doesn't directly query SQLite. It requests the data from FastAPI, and FastAPI retrieves it from SQLite.