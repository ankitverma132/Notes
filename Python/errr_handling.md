# **Error Handling**

## Error handling is important because the API call can fail for several reasons — not just Python errors.

Let's understand it using your Recipe Genie project.
1. Common errors while calling an LLM
Error	                Why it happens
Authentication error	Invalid or missing API key
Rate limit (429)	    Too many API requests
Model not found (404)	Incorrect or unavailable model name
Network error	        Internet connection or timeout
Server error (500/503)	LLM provider's server issue
Invalid request (400)	Incorrect API request or input


### Basic error handling using try-except
Your normal Gemini call:
from google import genai

client = genai.Client(api_key=api_key)

response = client.models.generate_content(
    model="gemini-3.5-flash-lite",
    contents="Explain machine learning"
)

print(response.text)

Let's add error handling:
from google import genai

try:
    client = genai.Client(api_key=api_key)

    response = client.models.generate_content(
        model="gemini-3.5-flash-lite",
        contents="Explain machine learning"
    )

    print(response.text)

except Exception as e:
    print("Something went wrong:", e)

What happens here?
- try: Python attempts to execute the API call.
- except: If an error occurs, Python catches it.
- Exception as e: Stores the error details in variable e.
This prevents your application from crashing due to an unhandled exception.


### Better error handling with specific exceptions
Instead of catching every error using Exception, handle different errors separately.

from google import genai
from google.genai import errors

try:
    client = genai.Client(api_key=api_key)

    response = client.models.generate_content(
        model="gemini-3.5-flash-lite",
        contents="Explain machine learning"
    )

    print(response.text)

except errors.APIError as e:

    if e.code == 401 or e.code == 403:
        print("Authentication failed. Check your API key.")

    elif e.code == 429:
        print("Rate limit exceeded. Try again later.")

    elif e.code == 404:
        print("Model not found. Check the model name.")

    elif e.code >= 500:
        print("LLM server error. Please try again later.")

    else:
        print("API error:", e)

except Exception as e:
    print("Unexpected error:", e)


Note: The Google Gen AI SDK exposes APIError; exact exception details can vary by SDK version. You can inspect the installed SDK's documentation for additional exception types.

### Add error handling to your Recipe Genie Streamlit app
You can use this pattern:

if st.button("Generate Recipe"):

    try:
        with st.spinner("Generating your recipe..."):

            client = genai.Client(api_key=api_key)

            response = client.models.generate_content(
                model="gemini-3.5-flash-lite",
                contents=prompt
            )

            if response.text:
                st.markdown(response.text)
            else:
                st.warning("The model returned an empty response.")

    except Exception as e:
        st.error(f"Failed to generate recipe: {e}")

This else handles a different situation — when the API call succeeds but returns an empty response.

In a production application, avoid displaying raw exception details to users. Log the technical error separately and show a friendly message.


### Important concept: Retry
Sometimes an API fails temporarily. Instead of immediately showing an error, you can retry the request.

For example:

import time

for attempt in range(3):

    try:
        response = client.models.generate_content(
            model="gemini-3.5-flash-lite",
            contents=prompt
        )

        print(response.text)
        break

    except Exception as e:
        print(f"Attempt {attempt + 1} failed:", e)

        if attempt == 2:
            print("All attempts failed.")

        else:
            time.sleep(2)

            