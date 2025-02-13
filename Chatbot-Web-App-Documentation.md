# Chatbot Web App Documentation

## Overview
This project is a **Streamlit-based AI chatbot** that uses **Llama 3 (8B-8192)** via **LangChain** and **Groq API**. The chatbot takes user input, processes it using an AI model, and returns a response.

## Installation

### Prerequisites
Ensure you have the following installed:
- **Python 3.8+**
- **pip** (Python package manager)
- **Virtual Environment (Optional but recommended)**

### Clone the Repository
```bash
git clone https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team3.git
cd csusb_spring2025_cse6550_team3
```

# Install Dependencies
```bash
pip install -r requirements.txt
```

# Set Up API Key
### Before running the application ,Set up your **Groq API Key**:
```bash
export GROQ_API_KEY="your_api_key_here"  # Linux/Mac
set GROQ_API_KEY="your_api_key_here"  # Windows (cmd)
$env:GROQ_API_KEY="your_api_key_here"  # Windows (PowerShell)
```
# Running the Chatbot
### To launch the Streamlit app:
```bash
streamlit run app.py
```
# Code Structure
## app.py

The main script contains:

1. Imports necessary libraries (streamlit, langchain, os)
1. Loads API key from the environment
1. Initializes the chatbot with Llama 3
1. Displays a simple UI for user interaction
1. Processes user input and returns AI-generated responses



Key Code Section
```bash 
import streamlit as st
from langchain.chat_models import init_chat_model
from langchain.schema import SystemMessage, HumanMessage, AIMessage
import os
```
*  Imports necessary modules
```bash
api_key = os.getenv("GROQ_API_KEY")
if not api_key:
    st.error("Error: Please set your GROQ_API_KEY environment variable.")
    st.stop()
```
* Retrieves GROQ_API_KEY and stops execution if not found
```bash
chat = init_chat_model("llama3-8b-8192", model_provider="groq")
messages = [SystemMessage(content="You are a helpful AI assistant.")]
```
* Initializes Llama 3 model with Groq as provider
```bash
user_input = st.text_input("Type your message:")
if st.button("Send"):
    if user_input:
        messages.append(HumanMessage(content=user_input))
        response = chat.invoke(messages)
        ai_message = AIMessage(content=response.content)
        messages.append(ai_message)
        st.write(f"Chatbot response: {response.content}")
    else:
        st.warning("Please enter a message before sending.")
```
* Captures user input, generates a response, and displays it

# Running in Jupyter Notebook

To use this code in Jupyter Notebook, follow these steps:

1. Install Jupyter (if not already installed)
```bash
pip install jupyter
```
2. Open Jupyter Notebook
```bash
jupyter notebook
```
3. Create a new Notebook and execute the following:
```bash
import os
from langchain.chat_models import init_chat_model
from langchain.schema import SystemMessage, HumanMessage, AIMessage

# Set API Key
os.environ["GROQ_API_KEY"] = "your_api_key_here"

# Initialize Chatbot
chat = init_chat_model("llama3-8b-8192", model_provider="groq")
messages = [SystemMessage(content="You are a helpful AI assistant.")]

# User Input
user_input = "Hello, AI!"
messages.append(HumanMessage(content=user_input))

# Get Response
response = chat.invoke(messages)
ai_message = AIMessage(content=response.content)
messages.append(ai_message)

# Display Response
print(f"Chatbot Response: {response.content}")
```
## Troubleshooting

* API Key Error → Ensure GROQ_API_KEY is correctly set
* ModuleNotFoundError → Run pip install -r requirements.txt
* Streamlit App Not Loading → Restart and run streamlit run app.py




