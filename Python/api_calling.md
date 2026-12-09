# **API Calling using Requests**

## What is the requests library?
requests is a Python library used to send HTTP requests to APIs and receive responses.

For example:
- Fetch user details from an API.
- Send data to another application.
- Call an LLM API.
- Integrate third-party services.
Install it:
python -m pip install requests


Import it:
import requests

## GET request — fetch data
Let's use a free practice API.

API: https://jsonplaceholder.typicode.com/users/1

import requests

url = "https://jsonplaceholder.typicode.com/users/1"

response = requests.get(url)

print(response.status_code)
print(response.text)


Output will contain user information in JSON format.

But what are these?
- requests.get(url) → Sends a GET request.
- response.status_code → HTTP status code (200 means success).
- response.text → Response as a string.

### Convert response into Python dictionary
data = response.json()print(data["name"])print(data["email"])

response.json() converts the JSON response into Python data (usually a dictionary).

## POST request — send data
Suppose you want to create a user.
import requests

url = "https://jsonplaceholder.typicode.com/users"

user = {
    "name": "Ankit",
    "email": "ankit@gmail.com",
    "username": "ankit123"
}

response = requests.post(url, json=user)

print(response.status_code)
print(response.json())

Here:
- requests.post() sends a POST request.
- json=user automatically converts your Python dictionary into JSON and sets the appropriate content type.
- response.json() reads the API response.

Note: JSONPlaceholder is a fake testing API. It simulates creation but doesn't permanently save your user.

## API calling with headers
Sometimes APIs require authentication.

headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

response = requests.get(
    url,
    headers=headers
)


Headers carry additional information with your request, such as authentication tokens and content types.

Never hardcode real API keys in production code. Use environment variables.

## Handling API errors
This is particularly important in real applications.
import requests

try:
    response = requests.get(
        "https://jsonplaceholder.typicode.com/users/1",
        timeout=10
    )

    response.raise_for_status()

    data = response.json()

    print(data["name"])

except requests.exceptions.Timeout:
    print("API request timed out")

except requests.exceptions.HTTPError as e:
    print("HTTP error:", e)

except requests.exceptions.RequestException as e:
    print("API request failed:", e)


## How does this fit into GenAI development?
Consider a recipe application.

You might call:
- Gemini API to generate a recipe.
- Nutrition API to calculate calories.
- Weather API to suggest seasonal food.
- Database API to save user preferences.

Your Python application can orchestrate all these services using requests or their respective SDKs.

![alt text](image-7.png)

## Important difference: requests vs Gemini SDK
Feature	requests	        Gemini                      SDK
General-purpose HTTP calls	Yes	                        No
Direct HTTP configuration	Yes	                        Mostly abstracted
Gemini integration	        Possible through REST API	Built specifically for Gemini
JSON parsing	            Manual via .json()	        SDK provides response objects

The Gemini SDK internally handles much of the HTTP communication for you.


## Important concepts you just learned
Concept     	            What it does
requests.get()	          Sends GET request
params	                    Sends query parameters
response.status_code	    Checks HTTP status
response.json()	        Converts JSON into Python data
raise_for_status()      	Raises HTTP errors
timeout	                Prevents waiting indefinitely
try-except              	Handles errors


## Example:

### 1. Install required libraries
%pip install requests python-dotenv google-genai

### 2. Import libraries
import requests
from dotenv import load_dotenv
from google import genai

### 3. Initialize Gemini
load_dotenv()
client = genai.Client()

### 4. Get USD to INR exchange rate from Frankfurter API
url = "https://api.frankfurter.app/latest?from=USD&to=INR"

response = requests.get(url, timeout=10)
response.raise_for_status()

rate = response.json()["rates"]["INR"]

print("Current USD to INR rate:", rate)

// Getting currency data from Frankfurter

### 5. Stock details
number_of_stocks = 200
price_per_stock = 215

total_usd = number_of_stocks * price_per_stock
total_inr = total_usd * rate

### 6. Create prompt for Gemini
prompt = f"""
I own {number_of_stocks} NVIDIA stocks.

Price per stock: ${price_per_stock}
Total value in USD: ${total_usd}
USD to INR conversion rate: {rate}

Calculate the total value in Indian rupees.
Explain the calculation step by step.
Mention that taxes, brokerage and other charges are excluded.
"""

### 7. Send prompt to Gemini
llm_response = client.models.generate_content(
    model="gemini-3.5-flash-lite",
    contents=prompt
)

### 8. Display results
print("\n----- PYTHON CALCULATION -----")
print("Total USD:", total_usd)
print("Total INR:", round(total_inr, 2))

print("\n----- GEMINI RESPONSE -----")
print(llm_response.text)


## Passing API Key:


import requests

url = "https://api.frankfurter.app/latest"

params = {
    "from": "USD",
    "to": "INR"
}

response = requests.get(url, params=params)

print(response.json())

What if an API requires a key?
For another API that requires authentication, you might pass it through query parameters:

params = {
    "from": "USD",
    "to": "INR",
    "apikey": "YOUR_API_KEY"
}

response = requests.get(url, params=params)

Or through headers:

headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)

Remember: Different APIs specify different authentication methods. Frankfurter needs neither.

