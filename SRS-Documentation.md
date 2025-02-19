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




---

*This SRS document is maintained on the GitHub Wiki and will be updated as the project evolves.*


































