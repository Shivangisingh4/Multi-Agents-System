# AI Research Agent

An AI-powered Research Assistant built using LangChain, Mistral AI, Tavily Search, and Streamlit.

The application automatically:

* Searches the web for information on a topic
* Reads and extracts content from web pages
* Generates a structured research report
* Critiques and evaluates the generated report

## Features

* AI Search Agent
* Web Page Reader Agent
* Automated Research Report Generation
* Report Evaluation & Scoring
* Streamlit Web Interface
* Powered by Mistral AI

## Tech Stack

* Python
* LangChain
* Mistral AI
* Tavily Search API
* Streamlit
* BeautifulSoup
* Requests

## Project Structure

```text
AI-Research-Agent/
│
├── app.py
├── agents.py
├── tools.py
├── requirements.txt
├── README.md
├── .env
└── .gitignore
```

## Installation

### Clone Repository

```bash
git clone https://github.com/your-username/AI-Research-Agent.git
cd AI-Research-Agent
```

### Create Virtual Environment

```bash
python -m venv .venv
```

### Activate Virtual Environment

Windows:

```bash
.venv\Scripts\activate
```

Mac/Linux:

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file in the project root:

```env
MISTRAL_API_KEY=your_mistral_api_key
TAVILY_API_KEY=your_tavily_api_key
```

## Running the Application

### Streamlit UI

```bash
streamlit run app.py
```

The application will open in your browser.

## Workflow

1. User enters a research topic.
2. Search Agent gathers relevant sources from the web.
3. Reader Agent extracts content from URLs.
4. Writer Chain creates a detailed research report.
5. Critic Chain evaluates the report and provides:

   * Score
   * Strengths
   * Areas for Improvement
   * Final Verdict

## Example Topics

* Future of Artificial Intelligence
* Impact of Quantum Computing
* Renewable Energy Trends
* Latest Developments in Large Language Models
* Space Exploration Technologies

## APIs Used

### Mistral AI

Used for:

* Research report generation
* Report evaluation
* Agent reasoning

### Tavily Search

Used for:

* Web search
* Source discovery

## Future Improvements

* PDF Export
* Multi-Agent Collaboration
* Research History
* Citation Verification
* Vector Database Integration
* RAG-Based Research System

