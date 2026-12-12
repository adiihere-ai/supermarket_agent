# HCCDA-AI Final Lab 2 – Campus Mart Assistant

**Student Name:** Abdul Ahad
**Roll Number:** Not Assigned
**Class:** HCCDA-AI – Evening Class Batch 2

## Project Overview

Campus Mart Assistant is an AI-powered supermarket customer support agent built using **Retrieval-Augmented Generation (RAG)** and **Model Context Protocol (MCP)**.

It answers store-policy questions using a policy document and checks product availability and prices using an MCP server.

## Technologies Used

- Python
- LangChain
- LangGraph
- Ollama
- Qwen 3.5 (4B)
- Nomic Embed Text
- FastMCP
- InMemoryVectorStore
- RAG and MCP

## Project Structure

```text
supermarket_agent/
│
├── data/
│   └── store_policy.txt
│
├── screenshots/
│
├── agent.py
├── stock_server.py
├── README.md
├── .gitignore
└── LAB_INSTRUCTIONS.txt
```

## Main Features

**1. RAG – Search Policy**
- Reads the Campus Mart policy document.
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

| Test | Expected Tool | Result |
|---|---|---|
| Opened biscuits return | search_policy | Passed |
| Rice availability and price | check_stock | Passed |
| Home delivery charges | search_policy | Passed |
| Milk availability and JazzCash | Both tools | Passed |
| Owner of Campus Mart | No tool | Passed |

**Overall Result: 5/5 Tests Passed**

## How to Run

Install the required packages:

```bash
pip install "langchain[mcp]" langchain-text-splitters fastmcp langchain-ollama langchain-google-genai numpy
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

## Screenshots

Project execution screenshots are available in the `screenshots/` directory.

## Security

No API keys, passwords, or sensitive credentials should be committed to this repository.
