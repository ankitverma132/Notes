# **Chatbot With Memory**

Build chatbot memory manually using a Python list, instead of relying on Gemini's built-in Chat session.

### Create conversation memory
conversation = []

This is an empty Python list.

Think of it as the chatbot's memory. Every message exchanged between the user and AI will be stored here.

Initially:
conversation = []


### Define the chat function
def chat(user_message):

Every time the user sends a message, this function gets called.

For example:
chat("Hi, my name is Dhaval")

Here, user_message contains "Hi, my name is Dhaval".

### Store the user's message
conversation.append({
    "role": "user",
    "parts": [{"text": user_message}]
})

Let's understand this.

You're adding a dictionary to the conversation list.
- role: Identifies who sent the message.
- user: Indicates that the message came from the user.
- parts: Contains the actual message content.
- text: The user's message.
After the first message, memory looks like:

conversation = [
    {
        "role": "user",
        "parts": [{"text": "Hi, my name is Dhaval"}]
    }
]




### Send the entire conversation to Gemini
response = client.models.generate_content(
    model="gemini-2.5-flash",
    contents=conversation
)
This is the most important part.

Notice:
contents=conversation

You're not sending just the latest message.
You're sending the entire conversation history.
Gemini can now understand the previous messages and use that context to generate its response.

### Extract the AI response
reply = response.text

Suppose Gemini responds:

Hello Dhaval! Nice to meet you.

Now reply contains that text.

The try-except handles errors during the API call.
except Exception as e:    
    return f"Sorry, something went wrong: {e}"



If the API call fails, the function returns an error message.
Notice that return immediately exits the function, so the remaining code is skipped.

### Store the AI's response in memory

conversation.append({
    "role": "model",
    "parts": [{"text": reply}]
})

This is equally important.

You're storing the AI's response too.

Why?

Because conversation is a two-way interaction. Gemini needs both the user's previous messages and its own previous responses to understand the complete context.

Now memory looks like:

conversation = [
    {
        "role": "user",
        "parts": [{"text": "Hi, my name is Dhaval"}]
    },
    {
        "role": "model",
        "parts": [{"text": "Hello Dhaval! Nice to meet you."}]
    }
]

Finally:

return reply

Returns the AI response to whoever called the function.


### Let's understand the complete execution
Suppose you execute:

chat("Hi, my name is Dhaval")

### Complete code to practise
conversation = []

def chat(user_message):

    # Store user message
    conversation.append({
        "role": "user",
        "parts": [{"text": user_message}]
    })

    try:
        # Send complete conversation
        response = client.models.generate_content(
            model="gemini-2.5-flash",
            contents=conversation
        )

        reply = response.text

    except Exception as e:
        return f"Sorry, something went wrong: {e}"

    # Store AI response
    conversation.append({
        "role": "model",
        "parts": [{"text": reply}]
    })

    return reply


### Try these calls one by one:
print(chat("Hi, my name is Dhaval"))
print(chat("What is my name?"))
print(chat("What did I tell you in my first message?"))
