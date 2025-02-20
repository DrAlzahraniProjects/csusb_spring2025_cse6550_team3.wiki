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
This SRS document outlines the requirements for the **CSUSB AI Chatbot** project. It details the functional and non-functional requirements, system interfaces, constraints, and design goals. This document serves as a reference for the development team, stakeholders, and future maintainers.

### 1.2 Product Scope

The project aims to develop a Retrieval-Augmented Generation (RAG) AI Chatbot to assist AI researchers at CSUSB. The chatbot will be deployed on the CSUSB CSE department web server and will provide intelligent, fast, and secure responses to research-related queries.

Key Features:
* AI-Powered Query Processing: Uses Natural Language Processing (NLP) to understand and respond to user questions accurately.
* Fast & Efficient Response: Generates answers in under 3 seconds using Llama 3 and FAISS for optimized retrieval.
* Secure & Reliable: Implements security measures such as DoS protection, access control, and encryption to ensure data safety.
* Web-Based Interface: Provides a user-friendly chat interface using WebSockets for real-time interaction.

This chatbot will serve as an AI-powered research assistant, helping students and faculty quickly access relevant AI research insights from both online sources and internal research repositories.

### 1.3 Intended Audience and Document Overview

**Intended Audience:**

This document is intended for the following stakeholders:

* Development Team (Team 3): Responsible for designing, implementing, and maintaining the AI chatbot.
* CSUSB CSE Faculty & Students: End users who will interact with the chatbot for AI research assistance.
* Project Managers & Stakeholders: Overseeing the progress, requirements, and deployment of the system.
* System Administrators & Security Teams: Ensuring secure deployment, compliance, and maintenance on the CSUSB CSE department web server.

This document outlines the software requirements for the AI Research Helper, providing a structured overview of its functional and non-functional requirements, system constraints, and technical specifications to guide the development process.

**Document Overview:**
- **Section 1:** Introduction and scope.
- **Section 2:** Overall description of the system.
- **Section 3:** Specific requirements including external interfaces, functional requirements, and use case models.
- **Section 4:** Non-functional requirements, such as performance and security.
- **Section 5:** Other requirements and appendices.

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
* WebSockets
  > A protocol enabling real-time, two-way communication between clients and servers.
* Burp Suite
  > A cybersecurity tool for identifying web application vulnerabilities.
* ZAP (Zed Attack Proxy)
  > An open-source security scanner detecting web application security flaws.


### 1.5 Document Conventions

* **Bold Text** highlights key terms, concepts, and important system components.
* **Bullet Points** are used to list requirements, features, and functionalities clearly.
* **Diagrams & Figures** illustrate system architecture, workflows, and key processes.
* **Code Blocks** represent important configurations, API structures, or command-line instructions.

IEEE Formatting Standards are followed to maintain clarity and consistency.

### 1.6 References and Acknowledgments
- [IEEE SRS Template](https://www.ieee.org)
- Project guidelines and GitHub repository: [CSUSB AI Chatbot Repository](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team3.git)
- Contributions by all team members and advisor inputs.

---

## 2. Overall Description

### 2.1 Product Overview
The AI Research Helper is a Dockerized Python web application utilizing advanced Retrieval-Augmented Generation (RAG) and LLM-based AI models to assist researchers. It will be deployed on CSUSB’s web server and integrated into multiple research-related use cases:

AI Research Assistant: Provides AI research insights by retrieving and summarizing relevant papers.
CSUSB Academic Guide: Helps students navigate AI-related courses, resources, and faculty research.
Secure & Efficient Query Handling: Ensures quick response times (<3 seconds) with optimized retrieval methods.
Scalable and Secure Deployment: Uses Docker, WebSockets, and security tools like Burp Suite and ZAP.

### 2.2 Product Functionality
The AI Research Helper will:

* Process Research Queries: Understand and retrieve relevant AI research information with proper citations.
* Intelligent Assistance: Provide tailored responses for AI researchers, students, and faculty members.
* Real-Time Performance: Ensure responses are generated within 3 seconds using optimized retrieval techniques.
* Security & Feedback: Implement security measures and allow users to rate response accuracy for continuous improvement.

### 2.3 Design and Implementation Constraints
- Must be containerized using **Docker**.
- Developed in **Python** (with frameworks like Streamlit for the web interface).
- Critical performance requirement: responses must be generated in **under 3 seconds**.
- Security measures include limiting users to **10 questions per minute** and performing vulnerability scans with tools like Burp Suite, ZAP, and Docker Scout.

### 2.4 Assumptions and Dependencies
* Assumes stable internet connectivity for accessing research databases and external AI models.
* Dependent on Llama 3, FAISS, and LangChain for retrieval-augmented generation.
* Requires active collaboration between developers, researchers, and the documentation team to maintain accuracy and system updates.
* Assumes the deployment environment follows CSUSB CSE department’s security policies and infrastructure requirements.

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
- F1: The chatbot shall process user queries using Llama 3 and RAG, providing accurate responses with citations.
- F2: The system shall retrieve AI research materials from external databases using FAISS and Scrapy.
- F3: The chatbot shall support multiple functionalities, including AI research assistance, study-related inquiries, and campus resource guidance.
- F4: The system shall enforce a rate limit to ensure fair usage and prevent DoS attacks.

### 3.3 Use Case Model
Use Case: AI Research Query Processing
* Actor: AI Researcher / CSUSB Student
* Precondition: The user accesses the chatbot interface on the CSUSB web server.

#### Basic Flow:
1. The user enters a research-related query.
1. The chatbot processes the query using Llama 3 and RAG.
1. The system retrieves relevant data from AI research repositories using FAISS and Scrapy.
1. The chatbot generates a response with proper citations.
1. The response is displayed to the user within 3 seconds.

#### Alternative Flow:
* If the query cannot be answered due to missing data, the chatbot provides suggestions for refining the query.
* If the user exceeds the rate limit, an error message is displayed to prevent DoS attacks.

---

## 4. Other Non-functional Requirements

### 4.1 Performance Requirements
The chatbot must generate responses within 3 seconds for AI research queries.
The system must support 100+ concurrent users without performance degradation.

### 4.2 Safety and Security Requirements
#### Security:
* Implement Denial-of-Service (DoS) protection by limiting the number of queries per user.
* Regularly conduct security audits using Burp Suite, ZAP, and Docker Scout to identify vulnerabilities.
* Ensure secure API authentication and enforce access control policies for research data.
#### Data Safety:
* All user interactions and query logs must follow CSUSB security guidelines.
* No sensitive data should be stored permanently to protect user privacy.

### 4.3 Software Quality Attributes
* Reliability: Ensure 99.9% uptime, minimizing downtime for AI researchers.
* Maintainability: Use a modular architecture to facilitate easy updates and debugging.
* Usability: The chatbot interface must be intuitive and user-friendly, supporting researchers with minimal learning curve.

---

## 5. Other Requirements
* **Documentation**: All project documentation, including this SRS, will be maintained on the GitHub Wiki for accessibility and version control.
* **Legal and Compliance**: Ensure all components adhere to CSUSB and CSE department policies regarding software deployment and data security.
* **Internationalization**: Assess the need for multi-language support based on user demographics and research requirements.

---


*This SRS document is maintained on the GitHub Wiki and will be updated as the project evolves.*


































