# Software Requirements Specifications

for

**AI Research Helper**

Version 1.0

Prepared by

Group Name: [csusb_spring2025_cse6550_team3](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team3)

| Name          | e-mail | 
|---------------|-------------|
| Patel, Meet Vinodkumar  | meetvinodkumar.patel5297@coyote.csusb.edu |  
| Lnu, Nikita  | nikita4893@coyote.csusb.edu |  
| Patel, Kishan Sanjaykumar | kishansanjaykumar.patel5514@coyote.csusb.edu | 
|Martinez, Raymond Peter|raymond.martinez0060@coyote.csusb.edu|| 
|Oishi, Anika Mehjabin|anikamehjabin.oishi9475@coyote.csusb.edu|
|Lyu, Xiaoyu|xiaoyu.lyu2699@coyote.csusb.edu|
|Matthews, Joshua Bradley|joshua.matthews0371@coyote.csusb.edu|

Instructor: [Dr.Alzahrani, Nabeel](https://www.csusb.edu/profile/alzahran)

Course: CSE 6550: Software Engineer Concepts Spring 2025

## 1. Introduction

### 1.1 Document Purpose
This Software Requirements Specification (SRS) describes the functional and non-functional requirements for the AI Chatbot project. The system consists of two AI agents, Alpha and Beta, engaging in an automated text-based dialogue where Alpha asks questions, and Beta responds using an AI-enhanced knowledge corpus. The chatbot will handle both answerable and unanswerable queries, improving response accuracy and relevance.

### 1.2 Product Scope

The AI Chatbot project is a Python Dockerized WebApp designed for AI-driven conversational assistance. It aims to:

* Simulate a natural Q&A exchange between AI agents.

* Process 10 automated interactions per session (5 answerable, 5 unanswerable).

* Utilize Grok, DeepSeek, and ChatGPT to enhance dialogue generation.

* Integrate with Google Colab to align with the project requirements.

* Provide a scalable framework for future research and improvements

Key Features:
* AI-Powered Query Processing: Uses Natural Language Processing (NLP) to understand and respond to user questions accurately.
* Fast & Efficient Response: Generates answers in under 3 seconds using Llama 3 and FAISS for optimized retrieval.
* Secure & Reliable: Implements security measures such as DoS protection, access control, and encryption to ensure data safety.
* Web-Based Interface: Provides a user-friendly chat interface using WebSockets for real-time interaction.

This chatbot will serve as an AI-powered research assistant, helping students and faculty quickly access relevant AI research insights from both online sources and internal research repositories.

### 1.3 Intended Audience and Document Overview

**Intended Audience:**

This document is intended for:

* Developers – Implementing and maintaining the chatbot.

* Project Managers – Overseeing progress and ensuring project goals.

* Professors and Evaluators – Assessing the project based on specifications.

* End Users – Interacting with the chatbot for research purposes.

This document outlines the software requirements for the AI Research Helper, providing a structured overview of its functional and non-functional requirements, system constraints, and technical specifications to guide the development process.


### 1.4 Definitions, Acronyms, and Abbreviations

* AI (Artificial Intelligence)
  > Machines simulating human intelligence for tasks like learning and decision-making.
* RAG (Retrieval-Augmented Generation)
  > Enhances AI responses by retrieving relevant external knowledge efficiently.
* LLM (Large Language Model)
  > A deep-learning model trained on massive text data for reasoning.
* FAISS (Facebook AI Similarity Search)
  > A library optimizing large-scale similarity search for fast retrieval.
* API (Application Programming Interface)
  > A set of rules enabling software applications to communicate.
* CSUSB (California State University, San Bernardino)
  > A public university in California specializing in various disciplines.
* VS Code (Visual Studio Code)
  > A lightweight, powerful code editor with debugging and extensions.
* Docker
  > A platform for building, shipping, and running containerized applications.
* Colab 
  > Google Colaboratory for cloud-based execution


### 1.5 Document Conventions

* **Bold Text** highlights key terms, concepts, and important system components.
* **Bullet Points** are used to list requirements, features, and functionalities clearly.
* **Diagrams & Figures** illustrate system architecture, workflows, and key processes.
* **Code Blocks** represent important configurations, API structures, or command-line instructions.

IEEE Formatting Standards are followed to maintain clarity and consistency.

### 1.6 References and Acknowledgments
- [IEEE SRS Template](https://www.ieee.org)
- Project guidelines and GitHub repository: [CSUSB AI Chatbot Repository](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team3.git)
- Sample GitHub repositories and documentation guidelines

---

## 2. Overall Description

### 2.1 Product Overview

The AI Chatbot system will simulate a podcast-style conversation between two AI agents. The chatbot is designed for AI-driven research assistance and will be deployed as a Dockerized WebApp. It integrates with FAISS for vector search, LangChain for contextual processing, and StreamLit for UI rendering.

### 2.2 Product Functionality

* AI-Agent Conversations: Alpha asks questions, Beta responds.
* Automated 10-Question Dialogue: 5 answerable, 5 unanswerable.
* AI Tool Integration: Uses Grok, DeepSeek, ChatGPT.
* Google Colab Formatting Compliance: Ensures consistency.
* Scalability & Security: Supports multi-agent integration and secure API usage.

### 2.3 Design and Implementation Constraints

- Developed in **Python** (with frameworks like Streamlit for the web interface).
- Must be implemented using Python (Dockerized WebApp).
- Requires LLM-based AI processing.
- Follows the IEEE SRS documentation format.
- Requires deployment via GitHub and Google Colab.

### 2.4 Assumptions and Dependencies

* Assumes availability of Grok, DeepSeek, ChatGPT APIs.
* Requires access to Google Colab for execution.
* Dependent on FAISS for vector search and LangChain for dialogue processing.

---

## 3. Specific Requirements

### 3.1 External Interface Requirements

#### 3.1.1 User Interfaces
* Web Interface: A user-friendly chatbot accessible via the CSUSB CSE department web server.
* Interactive Features: Supports real-time responses and research-based query processing.
* Mobile Responsiveness: The interface will adapt to different screen sizes for accessibility.

#### 3.1.2 Hardware Interfaces
The system will run on CSUSB’s web servers, utilizing Docker containers for efficient deployment and management.

#### 3.1.3 Software Interfaces

APIs:

* /chat: Processes user queries using Llama 3 and FAISS.
* /retrieve: Retrieves AI research documents from external databases.
* /health-check: Monitors system performance and security status.


### 3.2 Functional Requirements
- F1: AI-Agent Conversation
> The system shall facilitate a text-based dialogue between two AI agents.
> Alpha shall generate questions, and Beta shall provide AI-enhanced responses.

- F2: Automated Dialogue Session
> The conversation shall run automatically for 10 questions (5 answerable, 5 unanswerable) before stopping.

- F3: AI Tool Utilization
> The chatbot shall integrate Grok, DeepSeek, and ChatGPT for generating responses.

- F4: Google Colab Formatting Compliance
> The project notebook shall be formatted to match the provided sample structure.

### 3.3 Use Case Model

Use Case: AI Chatbot Q&A Session

* Actors: AI Agent Alpha, AI Agent Beta

* Preconditions: AI models initialized and connected to knowledge corpus.

* Flow of Events:

>   1. Alpha generates a question.

>   2. Beta processes and provides an answer.

>   3. Loop continues for 10 interactions.

>   4. Session ends.

---

## 4. Other Non-functional Requirements

### 4.1 Performance Requirements
The chatbot must generate responses within 3 seconds for AI research queries.

### 4.2 Safety and Security Requirements

* The system shall ensure data privacy in AI model interactions.

* API access shall require authentication tokens.

### 4.3 Software Quality Attributes
* Scalability: Supports multi-agent extension.

* Reliability: Ensures high availability with error-handling mechanisms.

* Usability: Designed for research purposes with minimal user intervention.

---

## 5. Other Requirements
* Database Requirements: FAISS-based vector storage for query handling.

* Legal Compliance: Ensures AI-generated content follows ethical guidelines.

---
## Appendix A – Data Dictionary

| Term            | Description                            |
|----------------|----------------------------------------|
| AI Agent Alpha | Question-asking AI agent             |
| AI Agent Beta  | Response-generating AI agent         |
| FAISS          | Vector search library                |
| LangChain      | AI framework for managing conversations |



*This SRS document is maintained on the GitHub Wiki and will be updated as the project evolves.*


































