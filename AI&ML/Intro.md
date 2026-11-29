
Machine learning is all about teaching computers to learn from data - just like we learn from experience.

Machine Learning is a branch of Artificial Intelligence (AI) where computers learn patterns from data and use those patterns to make predictions or decisions without being explicitly programmed for every situation.

![Intro](image.png)

![alt text](image-1.png)


Instead of programming every step, we give machine lots of data and let them figure out patterns on their own.

Real-world example: House price prediction
Suppose you want to build an application that predicts house prices.

You collect historical data:
Area (sq ft)	Bedrooms	Price
800	2	₹40 lakh
1,000	2	₹50 lakh
1,200	3	₹65 lakh
1,500	3	₹80 lakh
2,000	4	₹1.1 crore

You give this data to an ML algorithm.

The algorithm learns relationships between:
- House area
- Number of bedrooms
- House price
Now someone enters:
- Area: 1,300 sq ft
- Bedrooms: 3
The trained model might predict ₹70 lakh.

Notice something important: We didn't explicitly write a rule saying every additional 100 sq ft increases the price by ₹5 lakh.

The model learned a relationship from historical data.





**How does Machine Learning actually work?**
There are five basic steps.
1. Data collection
   
   Collect historical house prices, customer information, transactions, etc.
2. Data preprocessing
   
   Clean missing values, remove duplicates, convert data into a usable format.
3. Model training
   
   Feed data into an algorithm so it can learn patterns.
4. Model evaluation
   
   Test how accurately the model predicts outcomes on unseen data.
5. Prediction (Inference)
   
   Deploy the trained model and use it to predict results for new inputs.



**Machine learning Real world applications:**
Youtube recommendation
Spam detection in gmail
Voice assistant(Siri, Alex)
Self driving cars
Face unlock on phones.

**Traditional programming vs Machine learning**

The fundamental difference is:
- Traditional Programming: Developer writes the rules.
- Machine Learning: Developer provides data, and the algorithm learns the rules.
Let's understand with an example.

public boolean isSpam(String email) {

    if (email.contains("win money")) {
        return true;
    }

    if (email.contains("claim prize")) {
        return true;
    }

    return false;
}

Here:
- You define the rules.
- Computer follows those rules.
- Output is generated based on your logic.
Traditional programming
Email + Developer-written rules
Program

Spam / Not Spam

Problem: What if a spam email says "Congratulations, you have won a lottery"?

Your existing rules might not detect it. You need to update your code.

2. Machine Learning
Now imagine you don't want to write these rules manually.

Instead, you collect thousands of emails.
Email content	            Label
Win money now	            Spam
Claim your prize	        Spam
Meeting at 10 AM	        Not Spam
Project status update	    Not Spam
Free gift waiting for you	Spam

You provide this data to an ML algorithm.

The algorithm learns patterns that distinguish spam from legitimate emails.
Machine Learning
Training data (emails + labels)
ML Algorithm

Trained Model

New email → Spam probability: 95%

Now the model can predict whether a new email is spam based on patterns it learned.

You didn't explicitly write all the rules.

3. Side-by-side comparison

Aspect	         Traditional	            ML
Logic	            Written by developer	   Learned from data
Input	            Data + rules	         Training data
Output	         Result	               Trained model
Improvement	      Change code/rules	      Train with better data/model
Best suited for	Clearly defined logic	Complex patterns


Today, Machine Learning powers everything from the apps on your phone to the systems behind hospitals, banks, and even space research. Learning ML means you're learning the language of the future.


**Difference Between AI, ML & DL**

1. Artificial Intelligence (AI)
AI is the broader concept of making machines perform tasks that normally require human intelligence. AI is big umbrealla - It is science of making machine smarter, just like humans.

Examples:
- Chatbots
- Self-driving cars
- Face recognition
- Chess-playing computers
- Virtual assistants
AI doesn't necessarily require Machine Learning. You can build AI systems using predefined rules as well.


AI Example:
Playing chess like human
Talking to Alexa
Driving car on its own

AI = Any system that mimcs human intelligence.

2. Machine Learning (ML)
Machine Learning is a subset of AI where machines learn patterns from data and make predictions without explicitly programming every rule.

For example, imagine building a spam detection system.

You provide thousands of emails labelled as:
- Spam
- Not Spam
The ML algorithm learns patterns from those emails.

When a new email arrives, the trained model predicts whether it is spam.

Other examples:
- House price prediction
- Fraud detection
- Product recommendations
- Yout tube recommandation system

3. Deep Learning (DL)
Deep Learning is a subset of Machine Learning that uses artificial neural networks with multiple layers to learn complex patterns.

It is inspired by how the human brain processes information, although artificial neural networks work very differently from biological brains.

Examples:
- Face recognition
- Speech recognition
- Self-driving cars
- Image generation
- Large Language Models (LLMs)
Deep Learning is particularly useful when working with large amounts of complex data such as images, audio and text.


4. Understand the relationship
Artificial Intelligence (AI)
Making machines intelligent

Machine Learning (ML)
Learning patterns from data

Deep Learning (DL)
Learning through multilayer neural networks


Think of it this way:
- AI is the overall field.
- ML is one approach to achieving AI.
- DL is one approach within ML


ChatGPT uses a Large Language Model (LLM), built using Deep Learning architectures called Transformers.

Here is the relationship between the three concepts:
![alt text](image-2.png)

Remember:
- AI = Making machines intelligent.
- ML = Making machines learn from data.
- DL = Making machines learn using deep neural networks.
One important point: Not all AI uses ML, and not all ML uses DL.


**My recommendation: Learn these concepts in order: AI fundamentals → ML fundamentals → Deep Learning → NLP → Transformers → LLMs → RAG → AI Agents.**


AI vs ML vs DL

So now you know — AI is the big picture, ML is the brain that learns from data, and Deep Learning is the super-powered brain built to handle really tough problems!






**Types of Machine Learning:**

Supervised Learning
Unsupervised Learning
Reinforcement Learning

**1.Supervised Learning:**
Definition: The model learns using labelled data, where both input and expected output are provided.

Example: House price prediction.
Input (Features)	Output (Label)
800 sq ft	      ₹40 lakh
1,000 sq ft	      ₹50 lakh
1,200 sq ft	      ₹65 lakh

The model learns the relationship between house features and prices.

There are two major types:
- Regression: Predicts continuous numerical values (house price, temperature).
- Classification: Predicts categories (spam/not spam, fraud/not fraud).

![alt text](image-3.png)

Here we trains the model with input and output variable both.
- 99% Machine application workes on supervised learning.


How we train model in Supervised learing:
Training of model is done using various methods and these are known as algorithms.
![alt text](image-4.png)

**2.Unsupervised Learning:**

Definition: The model learns from data without predefined labels and discovers hidden patterns or groups.
Here also we will get the data but we are not going to predict anything we will just find patters, Group similar items, Reduce complexity, spot outliers.   

Example: Customer segmentation.

Suppose an e-commerce company has 10,000 customers but doesn't know their categories.

ML can group them based on:
- Purchasing behaviour
- Spending habits
- Product preferences

These groups might be:
- Frequent buyers
- High-value customers
- Discount seekers

Common techniques:
- Clustering
- Dimensionality reduction
- Association rule learning

Real-world example: Customer segmentation
Imagine you are building an e-commerce application like Amazon.

You have 10,000 customers and want to understand their purchasing behaviour.

You collect the following information:
Customer	Monthly spending	Purchases/month
A	₹50,000	20
B	₹45,000	18
C	₹2,000	2
D	₹3,000	3
E	₹20,000	10
F	₹22,000	11

Now, notice something important.

We haven't assigned any customer category.

We haven't told the algorithm:
- A and B are premium customers.
- C and D are low-spending customers.
- E and F are regular customers.
We simply provide the data.

The algorithm identifies similarities between customers based on their spending and purchasing behaviour.

It may automatically discover three groups:
Group 1: High-value customers
Group 2: Low-value customers
Group 3: Regular customers


***What is Clustering?***
Clustering is one of the most common techniques in Unsupervised Learning.

Its objective is:
- Group similar data points together.
- Keep dissimilar data points in different groups.

![alt text](image-5.png)


For example:
- Customers with similar spending habits belong to one cluster.
- Customers with different spending habits belong to another cluster.
One popular clustering algorithm is K-Means.


- Unsupervised learnings are used with supervised learning to make models.

**3.Reinforcement Learning**
Definition: A model learns by interacting with an environment and receiving rewards or penalties for its actions.
Reinforcement Learning is a type of Machine Learning in which an agent learns to make decisions by interacting with an environment and receiving rewards or penalties for its actions.

Example: Teaching a robot to navigate a room.
1. Robot takes an action.
2. If it moves towards its destination, it gets a reward.
3. If it hits an obstacle, it receives a penalty.
4. It learns which actions produce better results.

Important terminology:
- Agent: Learner (robot).
- Environment: Surroundings.
- Action: What the agent does.
- Reward: Feedback received.

Reinforcement Learning is like training a dog. You don’t teach it everything directly — instead, you reward good behavior and ignore or punish bad actions.
Over time, the dog learns what actions give it treats. That’s the core idea of RL — learning by trial and error.


![alt text](image-6.png)
![alt text](image-7.png)