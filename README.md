# Research Agent

[](https://www.python.org/downloads/)
[](https://streamlit.io/)
[](https://www.langchain.com/)

A sophisticated, multi-agent research tool designed to provide detailed, accurate, and up-to-date answers to user queries. This agent leverages a combination of language models and a web search API to conduct comprehensive research, synthesize findings, and present a well-structured and referenced final report. The entire process is visualized through a user-friendly Streamlit interface.

## 🚀 Features

  - **Multi-Agent Workflow**: Utilizes a graph-based approach with distinct agents for query generation, parallelized web searching, content summarization, report writing, and final review.
  - **Dynamic Query Generation**: Intelligently creates a set of targeted search queries based on the user's initial question.
  - **Parallelized Research**: Deploys multiple "researcher" agents that work in parallel to gather information, significantly speeding up the data collection process.
  - **In-depth Summarization**: Each researcher summarizes its findings, focusing on facts and data directly relevant to the user's query.
  - **Fact-Checking and Review**: A dedicated reviewer agent scrutinizes the final report for accuracy, coherence, and support from the gathered sources, making corrections as needed.
  - **Interactive UI**: Built with Streamlit, the application provides real-time progress updates and a clean interface for user interaction and viewing the final report.
  - **Sourced and Referenced**: The final report includes citations and a list of URLs from which the information was gathered, ensuring transparency and verifiability.

## How It Works

The Research Agent operates as a state machine orchestrated by **LangGraph**. The process flows through a series of nodes, each performing a specific task:

1.  **`build_first_queries`**: Based on the user's input, this node generates 3 to 8 specific and diverse search queries.
2.  **`spawn_researchers`**: For each generated query, a new research task is initiated to run in parallel.
3.  **`single_search`**: Each research task uses the **Tavily API** to search the web. It then extracts the content from the top results and uses a language model to summarize the information, focusing on relevance to the original question.
4.  **`final_writer`**: This node aggregates all the summaries from the individual researchers. It then drafts a comprehensive final report, ensuring the content is well-organized and properly cited.
5.  **`reviewer`**: The generated report and the source summaries are passed to a reviewer agent. This agent fact-checks the report against the sources, identifies unsupported claims or inconsistencies, and, if necessary, edits the report to improve its accuracy and coherence.
6.  **`END`**: The final, reviewed report is presented to the user.

## Getting Started

### Prerequisites

  - Python 3.9 or higher
  - An API key from [Tavily](https://tavily.com/) for the web search functionality.

### Installation

1.  **Clone the repository:**

    ```bash
    git clone https://your-repository-url/research-agent.git
    cd research-agent
    ```

2.  **Create a virtual environment (recommended):**

    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install the required dependencies:**
    The project uses the packages listed in `requirments.txt`.

    ```bash
    pip install streamlit langgraph langchain python-dotenv langchain-ollama tavily-python
    ```

4.  **Set up your environment variables:**
    Create a file named `.env` in the root directory of the project and add your Tavily API key:

    ```
    TAVILY_API_KEY="your_tavily_api_key"
    ```

### Running the Application

1.  **Download the necessary language models:**
    This project uses two local language models via Ollama: `llama3.1:8b-instruct-q4_K_S` for general tasks and `deepseek-r1:8b` for reasoning and review. Ensure you have Ollama installed and have pulled these models:

    ```bash
    ollama pull llama3.1:8b-instruct-q4_K_S
    ollama pull deepseek-r1:8b
    ```

2.  **Launch the Streamlit app:**

    ```bash
    streamlit run research_agent.py
    ```

3.  Open your web browser and navigate to the local URL provided by Streamlit (usually `http://localhost:8501`).

## Code Overview

  - **`research_agent.py`**: The main script that contains the Streamlit user interface, the LangGraph state machine definition, and the logic for each agent/node.
  - **`prompts.py`**: Defines the prompts used to guide the behavior of the language models at each step of the process, from query generation to final review.
  - **`schemas.py`**: Contains the Pydantic data models (`QueryResults` and `ReportState`) that define the structure of the state that is passed between the nodes in the graph.
  - **`requirments.txt`**: A list of the Python packages required to run the project.

## Customization

  - **Language Models**: You can easily swap the language models used in `research_agent.py` by changing the `model` parameter in the `ChatOllama` initializations. You can use other models from Ollama or integrate with other LLM providers supported by LangChain.
  - **Prompts**: The behavior of each agent is heavily influenced by the prompts in `prompts.py`. You can modify these prompts to change the tone, structure, or focus of the generated content.
  - **Search API**: The agent uses Tavily for web searches. This can be replaced with other search tools available in the LangChain ecosystem by modifying the `single_search` node.