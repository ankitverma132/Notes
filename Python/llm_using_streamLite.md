# **LLM Using StreamLite**

Streamlit is a Python framework that lets you build web applications using only Python, without needing to write separate frontend code in React, HTML, CSS, or JavaScript.

### There are three main things involved:
1. Streamlit: Builds the user interface.
2. Gemini SDK: Connects Python to Google's LLM.
3. Prompt: Tells the LLM what recipe to generate.

### 1. What is Streamlit here?
Streamlit is a Python framework used to build the frontend of your application.

You import it here:
import streamlit as st

st is simply an alias for streamlit.
You use st to create UI components.

For example:
st.title("Recipe Genie")

cuisine = st.selectbox(
    "Cuisine",
    ["Indian", "Italian", "Chinese"]
)

ingredients = st.text_area("Enter ingredients")
generate = st.button("Generate Recipe")


### Streamlit converts these Python statements into an actual webpage.

In your application:
Streamlit code	        Purpose
st.set_page_config()	Configures webpage
st.markdown()	        Displays text and custom HTML
st.sidebar	            Creates sidebar
st.selectbox()	        Creates dropdown
st.slider()	            Creates slider
st.text_area()	        Accepts ingredients
st.button()	            Creates generate button
st.spinner()	        Displays loading indicator
st.error()	            Displays errors
st.warning()	        Displays warnings

Important: Streamlit does not call the LLM. It handles the user interface and application interaction.

2. How is Streamlit used when calling an LLM?
Look at the flow in your application:
![alt text](image-3.png)

### What is imported for calling the LLM?
You have two important imports:
import streamlit as st

try:
    from google import genai
except ImportError:
    genai = None

Their responsibilities are different.

First:
import streamlit as st

Used for building the UI and handling user interaction.

Second:
from google import genai
This imports Google's Gen AI SDK.

It allows your Python application to communicate with Gemini.

For example:
client = genai.Client(api_key=key)

This creates a Gemini API client using your API key.

### How is the prompt created?
This is the prompt-building part of your application:

prompt = f"""
Create exactly one complete recipe using the ingredients below.

Ingredients: {", ".join(ingredients)}
Cuisine: {cuisine}
Diet: {diet}
Servings: {servings}
Maximum cooking time: {cooking_time}
Extra preferences: {extra_notes or "None"}
"""

Here, f""" ... """ is a Python f-string.

It dynamically inserts the values entered by the user.

For example, suppose the user enters:
- Ingredients: Tomato, onion, rice
- Cuisine: Indian
- Diet: Vegetarian
- Servings: 2
The final prompt becomes:

Create exactly one complete recipe using the ingredients below.

Ingredients: Tomato, onion, rice
Cuisine: Indian
Diet: Vegetarian
Servings: 2
Maximum cooking time: 30 minutes
Extra preferences: None

### This is the instruction that gets sent to Gemini.
Which function actually calls the LLM?
This is the most important code:

client = genai.Client(api_key=key)

response = client.models.generate_content(
    model=model_name,
    contents=prompt,
)

Let's understand it:
Code	                            Meaning
genai.Client()	                    Creates Gemini API client
api_key=key	                        Authenticates your application
client.models.generate_content()	Calls the LLM to generate content
model=model_name	                Specifies which Gemini model to use
contents=prompt	                    Sends your prompt to the model
response	                        Stores the returned response

st.markdown(response.text)

### Remember these four things
Technology	        Responsibility
Streamlit	        Frontend / UI
Python	            Application logic
Google Gen AI SDK	Communication with Gemini
Gemini	            Understands prompt and generates recipe

Streamlit is not an LLM framework. It is a UI framework. Gemini SDK is what you use to call the LLM.