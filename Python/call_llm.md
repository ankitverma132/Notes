# **Call LLM**

## What does calling an LLM mean?
An LLM (Large Language Model) like GPT receives a prompt and generates a response.

For example:
![alt text](image-1.png)

You don't need to train an LLM yourself. You can call an existing model through an API.

What do you need?
For this example, we'll use OpenAI's API.

You need:
1. An OpenAI API key.
2. Python.
3. The OpenAI Python SDK.
4. An available API model.

Install the SDK in your Jupyter Notebook:

%pip install openai

Your first LLM API call
Set your API key in your Mac terminal:
export OPENAI_API_KEY="your_api_key"


Then run this in Jupyter:

from openai import OpenAI

client = OpenAI()

response = client.responses.create(
    model="gpt-4.1-mini",
    input="Explain machine learning in simple words"
)

print(response.output_text)

## Example: LLM calling using your Gemini recipe-generation example

Understand what we're building
We want a function that accepts:
- Ingredients
- Cuisine
- Diet preference
And asks Gemini to generate a recipe.

For example:

Input:

ingredients = ["Tomatoes", "lentils", "onion", "jeera", "salt"]
cuisine = "Indian"
diet = "Vegan"

Expected output: An Indian vegan recipe using those ingredients, within 100 words.

### Complete code with explanation
First, install the Google GenAI SDK in Jupyter:
%pip install google-genai

What is an SDK?
SDK stands for Software Development Kit.
Google provides a Python library that makes it easier to communicate with its Gemini API.
Without an SDK, you could make HTTP requests manually using Python's requests library.
With the SDK, Google provides ready-made methods for making those requests.


Now initialize the client:
from google import genai
client = genai.Client(api_key="YOUR_GEMINI_API_KEY")


Here we're importing Google's GenAI Python library.
What is a client?
A client is an object that manages communication between your Python application and Google's API.
It handles things such as:
- API authentication.
- Sending requests.
- Receiving responses.
- Handling API communication.

Get your API key from Google AI Studio.
For better security, use an environment variable instead of putting your actual API key in the notebook.

Understand the function
Here's your example, with the original structure preserved:

def generate_recipe(ingredients, cuisine, diet):

    '''
    Generate a recipe using ingredients provided.
    Cuisine can be "Italian", "Mexican", "Indian", "Any" etc.
    Diet can be "Vegan", "Vegetarian", "Jain", "Any" etc.
    '''

    prompt = f'''
    Generate one food recipe using these ingredients:
    {','.join(ingredients)}

    Recipe should not be more than 100 words

    Cuisine: {cuisine}
    Diet: {diet}
    '''

    response = client.models.generate_content(
        model="gemini-2.5-flash",
        contents=prompt
    )

    return response.text

Let's understand each part.
A. Function parameters
def generate_recipe(ingredients, cuisine, diet):


The function accepts three arguments.

They are dynamic, meaning you can pass different values every time you call the function.
B. Docstring
'''Generate a recipe using ingredients provided.'''

This describes what the function does.

It's documentation for developers, not a prompt sent to Gemini.

C. Prompt creation

prompt = f'''
Generate one food recipe using these ingredients:
{','.join(ingredients)}

This is called prompt engineering.


Recipe should not be more than 100 words

Cuisine: {cuisine}
Diet: {diet}
'''

This is the most important part of prompt engineering.

Notice f''' ... '''.

This is a Python f-string. It allows us to insert variables dynamically.

For example:

ingredients = ["Tomatoes", "lentils", "onion"]
cuisine = "Indian"
diet = "Vegan"

print(','.join(ingredients))

Output:
Tomatoes,lentils,onion

So Gemini receives a prompt similar to:

Generate one food recipe using these ingredients:
Tomatoes,lentils,onion

Recipe should not be more than 100 words

Cuisine: Indian
Diet: Vegan

D. Calling the LLM
response = client.models.generate_content(
    model="gemini-2.5-flash",
    contents=prompt
)

This is where the actual API call happens.
Code	            Meaning
client	            Gemini API client
models	            Model-related API operations
generate_content()	Sends prompt and generates content
model	            Specifies which Gemini model to use
contents	        Prompt sent to the model
response	        Object containing the generated response

Returning the response
return response.text

Gemini returns a response object.

response.text extracts the generated text.

We return that text from our Python function.

Calling the function
This is exactly what your screenshot does:
recipe = generate_recipe(
    ["Tomatoes", "lentils", "onion", "jeera", "salt"],
    "Indian",
    "Vegan"
)

print(recipe)

### Understand the complete architecture

![alt text](image-2.png)

