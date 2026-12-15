# FAQgent AI
### CUSTOMER SUPPORT ASSISTANT FOR FOOD DELIVERY

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) ![Gemini API](https://img.shields.io/badge/Google-Gemini%20API-4285F4) ![JSON](https://img.shields.io/badge/Data-JSON-555555) ![HTTPX](https://img.shields.io/badge/HTTP-HTTPX-blue)

A conversational customer support assistant that combines generative AI with rule-based order tracking to answer food delivery queries.

**Live Demo:** [Open FAQgent AI](REPLACE_WITH_STREAMLIT_APP_URL)

## 1. Project Overview

FAQgent AI is a college mini-project developed by a team of two members to demonstrate how AI can simplify customer support for food delivery services. Customers often need quick answers about order status, cancellations, refunds, payments and delivery policies.

The application uses the Google Gemini API to generate conversational responses grounded in a predefined FAQ dataset. A separate rule-based mechanism retrieves sample order information using order IDs. This hybrid approach combines flexible natural language interaction with structured data retrieval.

The project is a demonstration system using fictional order data, not an integration with a real food delivery platform.

## 2. Key Modules & Features

| Module | Description |
| --- | --- |
| AI-powered FAQ assistant | Generates contextual answers using Gemini and the local FAQ dataset. |
| Order tracking | Identifies order IDs and retrieves matching records from a local JSON file. |
| Conversation memory | Uses recent chat history to support contextual follow-up questions within a session. |
| Knowledge base | Maintains 25 predefined FAQs and five fictional sample orders. |
| Error handling | Handles API failures, rate limits, timeouts and unavailable order information. |
| Interactive chat interface | Provides a Streamlit-based interface with distinct user and assistant message alignment. |

## 3. Technology Stack

| Technology | Purpose |
| --- | --- |
| Python | Application logic and data processing |
| Streamlit | Interactive web interface and session management |
| Google Gemini API | Natural language response generation |
| HTTPX | HTTP requests to the Gemini API |
| JSON | Local FAQ and sample order storage |
| Git & GitHub | Version control and source code hosting |
| Streamlit Community Cloud | Application deployment |

## 4. Project Architecture

```mermaid
flowchart TD
    U[User] --> UI[Streamlit Chat Interface]
    UI --> A[Query Processing Agent]
    A --> D{Order ID detected?}
    D -->|Yes| O[Rule-based Order Lookup]
    O --> OD[(orders.json)]
    OD --> R[Response]
    D -->|No| F[FAQ Context and Recent Chat History]
    KB[(faqs.json)] --> F
    F --> G[Google Gemini API]
    G --> R
    R --> UI
```

The architecture separates structured order retrieval from AI-powered FAQ generation. Streamlit manages the user interface and conversation state, while Python coordinates the query-processing logic and external API requests.

## 5. Agentic Workflow

1. The user submits a question through the chat interface.
2. The agent examines the input for an order ID.
3. If an order ID is detected, the application searches the sample order dataset and returns the relevant information or a not-found response.
4. Otherwise, the application prepares the FAQ knowledge base and recent conversation history as context for Gemini.
5. Gemini generates a natural language response based on the supplied context.
6. The response is displayed in the chat interface and added to the session history.
7. API and network errors are handled with appropriate messages.

This is a lightweight hybrid agent with rule-based routing and LLM-powered responses, rather than a fully autonomous multi-agent system.

## 6. Project Directory Structure

```text
FAQgent-AI/
├── app.py                 # Main application and agent logic
├── faqs.json              # FAQ knowledge base
├── orders.json            # Fictional order records
├── requirements.txt       # Python dependencies
├── .gitignore             # Excluded local and sensitive files
└── README.md              # Project documentation
```

A local `.streamlit/secrets.toml` file is used for API credentials and must not be committed to GitHub.

## 7. Application Screenshots

<!-- Upload actual screenshots to the screenshots/ folder, then uncomment the relevant Markdown lines below. -->

<!-- ### Chat Interface
![Chat interface](screenshots/chat-interface.png)

### AI-powered FAQ Response
![FAQ response](screenshots/faq-response.png)

### Order Tracking
![Order tracking](screenshots/order-tracking.png) -->

## 8. Quick Start (Run Locally)

### Prerequisites

- Python 3 installed (Python 3.12 is a suggested starting point)
- Git installed
- A valid Google Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)

### Clone the repository

```bash
git clone https://github.com/codebyshreeved/FAQgent-AI.git
cd FAQgent-AI
```

### Create and activate a virtual environment

```bash
python -m venv venv
```

Windows (Command Prompt):

```cmd
venv\Scripts\activate
```

macOS/Linux:

```bash
source venv/bin/activate
```

### Install dependencies

```bash
python -m pip install -r requirements.txt
```

### Configure the Gemini API key

Create a folder named `.streamlit` in the project directory and create a file named `secrets.toml` inside it.

```toml
GEMINI_API_KEY = "YOUR_GEMINI_API_KEY"
```

Keep the actual key private. Ensure `.streamlit/secrets.toml` and `venv/` are excluded in `.gitignore`.

### Run the application

```bash
streamlit run app.py
```

Open `http://localhost:8501` in your browser.

## 9. Deployment Summary

The application is deployed using Streamlit Community Cloud with GitHub as the source repository.

| Configuration | Details |
| --- | --- |
| Hosting platform | Streamlit Community Cloud |
| Source repository | GitHub |
| Branch | `main` |
| Entry point | `app.py` |
| Dependencies | `requirements.txt` |
| API credentials | Streamlit Cloud Secrets |

The deployment uses the same application code and JSON datasets as the local version. API credentials are configured separately through Streamlit Cloud Secrets rather than stored in the public repository.

## 10. Group Contribution 

This project was developed collaboratively by two team members as part of a college mini-project.

<!-- Replace the placeholders with the actual names and agreed work division before publishing. -->

| Team Member | Core Responsibilities |
| :--- | :--- |
| **Member 1** | • Google Gemini API integration for AI-powered responses.<br>• Agentic workflow and query-processing logic.<br>• Rule-based order tracking and conversation memory.<br>• Prompt engineering and API error handling. |
| **Member 2** | • Streamlit user interface development and styling.<br>• FAQ and order dataset management using JSON.<br>• Integration of the AI agent with the application interface.<br>• GitHub repository management and Streamlit Cloud deployment. |

*Both members contributed to project planning, system architecture,
application testing, debugging and project documentation.*
