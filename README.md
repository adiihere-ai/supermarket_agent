# supermarket_agent

**Student Name:** Abdul Ahad
**Roll Number:**
**Class:** HCCDA-AI – Evening Class Batch 2

## Project Overview

Campus Mart Assistant is an AI-powered supermarket customer support agent built using **Retrieval-Augmented Generation (RAG)** and **Model Context Protocol (MCP)**.

It answers store-policy questions using a policy document and checks product availability and prices through an MCP server.

## Technologies Used

- Python
- LangChain and LangGraph
- Ollama
- Qwen 3.5 (4B)
- Nomic Embed Text
- FastMCP
- InMemoryVectorStore
- NumPy
- RAG and MCP

## Project Structure

```text
supermarket_agent/
│
├── data/
│   └── store_policy.txt
│
├── screenshots/
│   ├── 01_fastmcp.png
│   ├── 02_question1.png
│   ├── 03_question2.png
│   ├── 04_question3.png
│   ├── 05_question4.png
│   └── 06_question5.png
│
├── agent.py
├── stock_server.py
├── README.md
├── .gitignore
└── LAB_INSTRUCTIONS.txt
```

## Main Features

**1. RAG – Search Policy**
- Reads the Campus Mart store policy document.
- Splits text into 300-character chunks with 50-character overlap.
- Generates embeddings using Nomic Embed Text.
- Retrieves the three most relevant policy chunks.

**2. MCP – Check Stock**
- Uses FastMCP to provide the `check_stock` tool.
- Checks product availability and quantity.
- Returns product size and price in PKR.

**3. AI Agent**
- Selects the appropriate tool based on the customer's question.
- Uses both tools for questions involving policy and stock.
- Avoids guessing when information is unavailable.

## Test Results

The agent was tested with five questions:

| # | Test Question | Tools Used | Result |
|---|---|---|---|
| 1 | Can I return an opened packet of biscuits? | search_policy | Passed |
| 2 | Is rice in stock, and what is its price? | check_stock | Passed |
| 3 | My order is Rs. 2,500. Is home delivery free? | search_policy | Passed |
| 4 | Is milk available, and can I pay with JazzCash? | Both tools | Passed |
| 5 | Who is the owner of Campus Mart? | No tool | Passed |

**Overall Result: 5/5 Tests Passed**

## How to Run

Install the required packages:

```bash
pip install "langchain[mcp]" langchain-text-splitters fastmcp langchain-ollama numpy
```

Pull the required Ollama models:

```bash
ollama pull qwen3.5:4b
ollama pull nomic-embed-text
```

Run the project from the `supermarket_agent` directory:

```bash
python agent.py
```

Make sure Ollama is running before executing the agent.

## Screenshots

The `screenshots/` directory contains evidence of the FastMCP server and all five test questions, including their tool usage and answers.

## Security

- No API keys, passwords, or sensitive credentials are committed to this repository.
- `.env`, virtual environments, and Python cache files are excluded using `.gitignore`.
