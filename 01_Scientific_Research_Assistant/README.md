# Project 01: Scientific Research Assistant Agent

## Overview

This project develops a basic LLM-powered Scientific Research Assistant Agent capable of searching scientific literature, retrieving relevant publications, and generating literature-grounded responses to scientific questions.

Built using Python and fundamental agentic AI concepts, the project integrates **Large Language Models (LLMs), tool calling, and Retrieval-Augmented Generation (RAG)** without relying on high-level agent frameworks.

The assistant uses an LLM to interpret user questions and decide when literature retrieval is required. Scientific publications are retrieved through the Europe PMC REST API, ranked using semantic similarity, and supplied to the LLM to generate evidence-informed responses.

## Objectives

- Understand how LLMs interact with external tools.
- Implement function calling and tool execution using Python.
- Retrieve scientific publications programmatically using Europe PMC.
- Understand text embeddings and semantic similarity.
- Build a basic Retrieval-Augmented Generation (RAG) pipeline.
- Integrate literature retrieval and RAG into an LLM-powered agent.
- Explore the distinction between conventional workflows and agentic systems.

## Technologies and Libraries

| Component | Technology |
|---|---|
| Programming language | Python |
| LLM provider | Groq API |
| LLM | `openai/gpt-oss-20b` |
| Literature database | Europe PMC |
| Literature retrieval | Europe PMC REST API |
| Embedding model | Sentence Transformers (`all-MiniLM-L6-v2`) |
| Similarity calculation | Scikit-learn (cosine similarity) |
| Numerical operations | NumPy |
| API communication | Requests |
| Environment management | Python virtual environment |
| API key management | python-dotenv |
| Development environment | VS Code / Jupyter Notebook |

## System Architecture

The project combines two complementary components:

### 1. Retrieval-Augmented Generation (RAG)

The RAG pipeline retrieves and ranks scientific publications before passing their abstracts to the LLM.

**Workflow:**

1. A scientific question is submitted.
2. Europe PMC retrieves candidate publications using the search query.
3. Retrieved records are formatted to extract relevant metadata and abstracts.
4. Sentence Transformers converts the abstracts into numerical embeddings.
5. The question is also converted into an embedding.
6. Cosine similarity ranks the retrieved abstracts according to their semantic relevance to the question.
7. The most relevant publications are supplied to the LLM as context.
8. The LLM generates a literature-grounded response.

### 2. LLM-Powered Agent with Tool Calling

The RAG pipeline is integrated into an agent that can decide when external literature retrieval is necessary.

**Workflow:**

1. The user submits a scientific question.
2. The LLM interprets the question and decides whether literature search is required.
3. If required, the LLM generates a structured tool call.
4. Python executes the corresponding literature-search function.
5. Newly retrieved publications are formatted and passed through the semantic retrieval pipeline.
6. The selected literature is returned to the LLM.
7. The LLM generates the final response using the retrieved evidence.

The LLM handles reasoning and tool selection, while Python and external services perform literature retrieval and numerical computations.

## Project Structure

```text
01_Scientific_Research_Assistant/
│
├── .venv/
├── .env
├── requirements.txt
├── README.md
└── scientific_research_assistant.ipynb
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/rcNibedita/Agentic-AI-for-Scientific-Discovery.git
```

Navigate to the project directory:

```bash
cd Agentic-AI-for-Scientific-Discovery/01_Scientific_Research_Assistant
```

### 2. Create a virtual environment

Python 3.13 is used for this project.

```bash
py -3.13 -m venv .venv
```

Activate the environment in Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Configure the Groq API key

Create a `.env` file in the project directory:

```text
GROQ_API_KEY=your_groq_api_key
```

The API key is loaded securely using `python-dotenv`.

**Note:** The `.env` file should never be committed to GitHub.

### 5. Run the notebook

Open `scientific_research_assistant.ipynb` in VS Code, select the project's `.venv` as the Jupyter kernel, and execute the notebook cells sequentially.

## Learning Outcomes

By completing this project, the following concepts are explored through implementation:

- LLM interaction through an API.
- Function schemas and structured tool calls.
- Tool registries and Python-based tool execution.
- External scientific database integration.
- Text embeddings and vector representations.
- Semantic search using cosine similarity.
- Retrieval-Augmented Generation.
- Agent orchestration and decision-making.
- Evidence-informed scientific response generation.

## Limitations

- Literature retrieval depends on the search query and Europe PMC database coverage.
- Semantic ranking is restricted to the candidate publications returned by the initial database search.
- Retrieval primarily uses abstracts rather than complete publications.
- Cosine similarity indicates semantic