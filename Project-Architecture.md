# **Project Architecture**
This page should include:
- High-level **system architecture diagram** (can be made using draw.io, Excalidraw, or any diagram tool).
- Explanation of major components (**FAISS**, **LangChain**, **Llama 3**, **Streamlit UI**, **Dockerized backend**).
- **How requests are processed** in the chatbot.

## **Example Content:**

# 🏗️ Project Architecture

## 🔹 System Overview
The AI Chatbot follows a modular architecture:

1. **Frontend**: Streamlit web app  
1. **Backend**: Python API handling user queries  
1. **RAG Pipeline**: Uses LangChain + FAISS for knowledge retrieval  
1. **Security Layer**: DoS protection, vulnerability scanning  
1. **Deployment**: Dockerized container hosted on CSUSB server  

## 🔹 Architecture Diagram


## 🔹 Workflow
1. User inputs a question on the Streamlit UI.
2. The query is processed by LangChain and FAISS.
3. The chatbot fetches relevant data and generates a response.
4. The response includes citations and highlights.
5. The UI displays the result.
