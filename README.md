# 🔬 Multi-Agent Research Automation System

An AI-powered research automation system built with **Python, LangChain, OpenAI, Tavily, and BeautifulSoup**. It uses specialized AI agents and LCEL chains to search the web, extract information from relevant webpages, generate structured research reports, and evaluate the quality of the generated reports.

---

## 📌 Project Overview

Researching a topic manually often involves searching multiple websites, opening articles, extracting relevant information, organizing findings, and preparing a structured report.

This project automates that workflow using a multi-agent architecture.

A user provides a research topic, and the system executes four stages:

1. **Search Agent** – Searches the web for recent and relevant information using Tavily.
2. **Reader Agent** – Extracts useful content from selected webpages using BeautifulSoup.
3. **Writer Chain** – Generates a structured research report using an LLM.
4. **Critic Chain** – Evaluates the generated report and provides a score and constructive feedback.

The workflow is orchestrated through a Python pipeline that maintains intermediate results in a shared state dictionary.

## ✨ Key Features

- **Automated Web Research:** Retrieves relevant web resources using the Tavily Search API.
- **Intelligent Web Scraping:** Extracts readable webpage content using Requests and BeautifulSoup.
- **Multi-Agent Architecture:** Separates research, reading, writing, and evaluation responsibilities.
- **Structured Report Generation:** Produces reports containing an introduction, key findings, conclusion, and sources.
- **AI-Based Report Evaluation:** Reviews the generated report and provides a score, strengths, areas for improvement, and a verdict.
- **Sequential Workflow Orchestration:** Passes information between agents and chains through a shared state.
- **LCEL Integration:** Uses LangChain Expression Language to compose the Writer and Critic chains.

## 🏗️ System Architecture

```text
                  USER
                    |
                    v
            Research Topic
                    |
                    v
          +-------------------+
          |    SEARCH AGENT   |
          |                   |
          | Tavily Web Search |
          +-------------------+
                    |
                    v
             Search Results
                    |
                    v
          +-------------------+
          |    READER AGENT   |
          |                   |
          | BeautifulSoup     |
          | Web Scraping      |
          +-------------------+
                    |
                    v
             Scraped Content
                    |
                    v
          +-------------------+
          |    WRITER CHAIN   |
          |                   |
          | Report Generation |
          +-------------------+
                    |
                    v
             Research Report
                    |
                    v
          +-------------------+
          |    CRITIC CHAIN   |
          |                   |
          | Quality Evaluation|
          +-------------------+
                    |
                    v
          +-------------------+
          |   FINAL OUTPUT    |
          |                   |
          | Report + Feedback |
          +-------------------+
```

## 🤖 Core Components

| Component | Responsibility | Technology |
|---|---|---|
| Search Agent | Finds relevant web resources | LangChain, Tavily |
| Reader Agent | Extracts webpage content | LangChain, Requests, BeautifulSoup |
| Writer Chain | Generates structured reports | LangChain LCEL, OpenAI |
| Critic Chain | Evaluates report quality | LangChain LCEL, OpenAI |
| Pipeline | Coordinates the complete workflow | Python |

### 1. Search Agent

The Search Agent gathers information about the user's research topic.

**Responsibilities:**
- Accepts a research query.
- Searches the internet using the Tavily API.
- Retrieves relevant search results.
- Collects page titles, URLs, and content snippets.
- Passes the search results to the next stage.

### 2. Reader Agent

The Reader Agent extracts detailed information from selected webpages.

**Responsibilities:**
- Receives the search results.
- Identifies relevant URLs.
- Uses the `scrape_url` tool to retrieve webpage content.
- Parses HTML using BeautifulSoup.
- Removes unwanted webpage elements such as scripts and navigation content.
- Extracts readable text for further processing.

The extracted content is passed to the Writer Chain.

### 3. Writer Chain

The Writer Chain transforms the collected research information into a structured report.

It uses a prompt template and an LLM through LangChain Expression Language (LCEL).

**Report structure:**
- Introduction
- Key Findings
- Conclusion
- Sources

The Writer Chain combines the search results and scraped content to generate a detailed report about the requested topic.

### 4. Critic Chain

The Critic Chain evaluates the report generated by the Writer Chain.

It reviews the report and provides:

- Score out of 10
- Strengths
- Areas for improvement
- Overall verdict

This evaluation helps identify gaps in the generated research and highlights areas that may need further investigation.

## 🔄 Workflow Orchestration

The `pipeline.py` module coordinates all four components.

The workflow follows these steps:

1. Accepts a research topic from the user.
2. Initializes a shared state dictionary.
3. Invokes the Search Agent and stores its output.
4. Passes the search results to the Reader Agent.
5. Stores the extracted webpage content.
6. Combines the search results and scraped content.
7. Invokes the Writer Chain to generate the report.
8. Passes the generated report to the Critic Chain.
9. Stores the evaluation feedback.
10. Returns the complete state containing the intermediate results and final outputs.

### Shared State

The pipeline uses a Python dictionary to maintain information between stages.

```python
state = {
    "search_results": None,
    "scraped_content": None,
    "report": None,
    "feedback": None
}
```

This makes intermediate results accessible to subsequent stages without requiring each component to repeat earlier operations.

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| LLM | OpenAI |
| LLM Model | GPT-4o-mini |
| AI Framework | LangChain |
| Agent Creation | LangChain `create_agent` |
| Chain Composition | LangChain Expression Language (LCEL) |
| Web Search | Tavily API |
| Web Scraping | BeautifulSoup |
| HTTP Requests | Requests |
| Environment Management | python-dotenv |
| Terminal Output | Rich |
| Package Management | uv |

## 📁 Project Structure

```text
multi_agent_system/
│
├── agents.py
│   └── Search Agent, Reader Agent,
│       Writer Chain, and Critic Chain
│
├── tools.py
│   └── Tavily search and webpage scraping tools
│
├── pipeline.py
│   └── End-to-end research workflow orchestration
│
├── requirements.txt
│   └── Project dependencies
│
├── .env
│   └── API keys (not committed to GitHub)
│
├── .gitignore
│   └── Files excluded from version control
│
└── README.md
    └── Project documentation
```

*The structure above describes the core backend files. Add `app.py` and any UI-related files only if they are present in your implementation.*

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10 or later (use the version compatible with your installed dependencies).
- OpenAI API key.
- Tavily API key.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

### 2. Create a Virtual Environment

Using `uv`:

```bash
uv venv
```

Activate the environment.

**Windows:**

```bash
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
uv pip install -r requirements.txt
```

Alternatively:

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

```env
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Replace the placeholder values with your actual API keys.

**Important:** Never upload your `.env` file or expose API keys in your GitHub repository.

## ▶️ Running the Project

Run the research pipeline from the terminal:

```bash
python pipeline.py
```

Enter a research topic when prompted.

Example:

```text
Enter a research topic:

What is the impact of artificial intelligence on the healthcare industry?
```

The system then executes the research workflow and displays the intermediate results, generated report, and critic feedback in the terminal.

## 📊 Expected Output

The pipeline returns a dictionary containing the outputs of each stage.

```python
{
    "search_results": "...",
    "scraped_content": "...",
    "report": "...",
    "feedback": "..."
}
```

The generated research report follows this general structure:

```text
RESEARCH REPORT

1. Introduction
   Overview of the research topic.

2. Key Findings
   Finding 1
   Finding 2
   Finding 3

3. Conclusion
   Summary of the major findings.

4. Sources
   References and URLs used during research.
```

The Critic Chain produces an evaluation in this general format:

```text
Score: X/10

Strengths:
- Clear organization
- Relevant information

Areas for Improvement:
- Additional supporting evidence
- More detailed analysis

Verdict:
A concise assessment of the report.
```

*These are illustrative output formats, not fixed results from every run.*

## ⚠️ Limitations

- Some websites may block automated requests or require JavaScript to display their content.
- Scraped content may be incomplete when a webpage restricts access.
- Report quality depends on the relevance and reliability of the retrieved sources.
- LLM-generated reports may contain inaccurate or unsupported statements and should be independently verified.
- API usage may incur costs depending on the provider and account limits.

## 🔮 Future Improvements

Potential enhancements include:

- Interactive Streamlit interface for submitting research topics.
- Real-time progress indicators for each stage.
- Downloadable research reports.
- Improved source validation and citation handling.
- More resilient webpage extraction.
- Research history and report storage.
- Deployment as a publicly accessible web application.

*These are planned enhancements, not claims about currently implemented functionality.*

## 🔐 Security

- Store API keys in environment variables.
- Keep `.env` out of version control.
- Add `.env` and virtual environment folders to `.gitignore`.
- Do not expose credentials in source code, screenshots, or logs.

## 👩‍💻 Author

**Lakshmi Aswitha**

AI/ML Enthusiast | Python | Machine Learning | Generative AI

GitHub: (https://github.com/AswithaLakshmi)

---

⭐ If you find this project useful, consider giving the repository a star!
