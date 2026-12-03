Why is Python so popular in AI/ML?
Python is one of the most popular programming languages for Artificial Intelligence (AI), Machine Learning (ML), Deep Learning and Generative AI.

The main reason is that Python makes it easier to build AI applications without having to write everything from scratch.

### Let's understand why.
1. Simple and readable syntax

2. Rich ecosystem of AI/ML libraries
    Python has a huge collection of libraries that simplify complex AI/ML tasks.
    Library	        Purpose
    NumPy	        Numerical computations and arrays
    Pandas	        Data manipulation and analysis
    Matplotlib	    Data visualization
    Scikit-learn	Traditional machine learning
    TensorFlow	    Deep learning
    PyTorch	        Deep learning
    Transformers	Working with pretrained AI models
    LangChain	    Building LLM-powered applications

3. Strong community and documentation
Python has a massive developer community.
- Lots of tutorials and courses.
- Extensive documentation.
- Open-source libraries.
- Solutions to common programming problems.
This makes learning and troubleshooting easier.

4. Excellent support for Generative AI
Most modern AI frameworks and tools provide Python support.

For example:
- OpenAI API
- Hugging Face
- LangChain
- LlamaIndex
- PyTorch
- Google Gemini APIs

5. Rapid development and experimentation
AI development involves a lot of experimentation:
1. Prepare the dataset.
2. Train a model.
3. Evaluate the model.
4. Change parameters.
5. Train again.
6. Compare results.

6. Python can integrate with other technologies
Python doesn't mean you have to abandon Java or your existing backend skills.

![alt text](image.png)


## Installing Python

### PIP stands for "Pip Installs Packages".

It is Python's package manager, used to install, update and uninstall external Python libraries (packages).

Think of it like Maven in Java or npm in JavaScript.


## Install Notebook

Jupyter Notebook is an interactive coding environment where you can write and execute Python code in small individual blocks called cells.

Think of it as a combination of:
- A Python code editor.
- A place to execute code.
- A notebook where you can write explanations and notes.
- A tool to visualize data using charts and graphs.

### python3 -m venv venv
This is an important command.

It creates a virtual environment for your Python project.

Let's understand why.

Suppose you have two projects:
Project	Required Pandas version
Project A	2.2
Project B	3.0

If you install everything globally, package versions can conflict.

Virtual environments solve this problem.

Breaking down the command:
- python3 = Run Python.
- -m = Execute a Python module as a script.
- venv = Python's built-in virtual environment module.
- venv (last one) = Name of the environment folder.

source venv/bin/activate
This activates your virtual environment.

Breaking it down:
- source = Execute a script in your current shell.
- venv/bin/activate = Activation script inside your virtual environment.
After activation, your terminal displays:

python3 -m pip install notebook
This installs Jupyter Notebook.