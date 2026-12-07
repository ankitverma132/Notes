# **Structured Output from LLM**

## What is structured output?
Normally, when you ask an LLM a question, it returns a natural-language response.

For example:

Prompt:
Suggest a healthy breakfast.


LLM response:
You can have 2 boiled eggs, a banana,
and a glass of milk. It provides protein
and energy to start your day.


This is unstructured text.

But suppose you want to use this response in your Python application. You may want separate fields for food name, ingredients, calories and protein.

You want something like:
{
    "food": "Boiled Eggs",
    "quantity": "2 eggs",
    "calories": 155,
    "protein": 13
}


This is called structured output.

The LLM returns data in a predefined format instead of free-flowing text.

## Why do we need structured output?
Imagine you're building a health tracking application.

You ask the LLM:
Suggest a breakfast for weight gain.
You want to display the response in your application:

To display this information reliably, you need predictable fields.
![alt text](image-4.png)


That's where structured output helps.


## Structured output using Pydantic
Since you've already learned Pydantic, let's connect it with LLMs.

Pydantic allows us to define the expected structure of the response.

First, define a model:

from pydantic import BaseModel

class Breakfast(BaseModel):
    food: str
    quantity: str
    calories: int
    protein: float

Let's understand:
Field	Data type
food	String
quantity	String
calories	Integer
protein	Float

This class defines the structure we expect from the LLM.

### Ask Gemini to return structured output
Using the Google Gen AI SDK:
from google import genai
from pydantic import BaseModel

class Breakfast(BaseModel):
    food: str
    quantity: str
    calories: int
    protein: float

response = client.models.generate_content(
    model="gemini-3.5-flash-lite",
    contents="Suggest a healthy breakfast for weight gain.",
    config={
        "response_mime_type": "application/json",
        "response_schema": Breakfast
    }
)

print(response.text)

Instead of ordinary text, Gemini is instructed to return JSON matching your schema.

Example response:
{
    "food": "Boiled Eggs",
    "quantity": "2 eggs",
    "calories": 155,
    "protein": 13.0
}

The exact nutritional values are illustrative, not guaranteed.

### Convert the response into a Python object
This is where Pydantic becomes useful.
breakfast = Breakfast.model_validate_json(response.text)

print(breakfast.food)
print(breakfast.calories)
print(breakfast.protein)

Output:
Boiled Eggs
155
13.0

Now you can access individual fields just like attributes of a Python object.

For example:
print(type(breakfast))

Output:
<class '__main__.Breakfast'>

## Understand the complete flow

![alt text](image-5.png)

