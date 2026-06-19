# LLM Zoomcamp Homework Repository

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This repository contains my personal submissions for the **LLM Zoomcamp** – a hands‑on course that walks through the fundamentals of large language models, prompting, retrieval‑augmented generation, and agentic workflows.

## 📚 Course Overview
- **Website:** https://datatalks.club/blog/llm-zoomcamp.html
- **Modules:** Prompt engineering, embeddings, vector stores, RAG, multi‑agent systems, and more.
- **Goal:** Build end‑to‑end applications that showcase the power of LLMs in real‑world scenarios.

## 📁 Repository Structure
```
├─ homeworks/            # Homework notebooks and helper scripts
│   └─ rag_helper.py      # Utility functions for the RAG assignment
├─ 01-agentic-rag.ipynb   # Jupyter notebook for the Agentic RAG assignment
├─ main.py                # Minimal entry‑point used for quick sanity checks
├─ README.md              # You are reading it!
├─ .env.example           # Example environment variables (API keys, etc.)
├─ pyproject.toml         # Project metadata & dependencies (Poetry)
└─ uv.lock                # Lock file for reproducible environments
```

## 🛠️ Setup & Installation
1. **Clone the repo**
   ```bash
   git clone https://github.com/tagny/llm-zoomcamp-tagny.git
   cd llm-zoomcamp-tagny
   ```
2. **Create a virtual environment** (using `uv` – a fast Python package manager)
   ```bash
   uv venv .venv
   source .venv/bin/activate
   ```
3. **Install dependencies**
   ```bash
   uv sync
   ```
4. **Configure environment variables**
   - Copy the example file:
     ```bash
     cp .env.example .env
     ```
   - Fill in your API keys (e.g., `OPENAI_API_KEY`).

## ▶️ Running the Assignments
- **Agentic RAG Notebook** – Open `01-agentic-rag.ipynb` in Jupyter/VS Code and execute the cells step‑by‑step.
- **Helper Script** – The `rag_helper.py` module provides reusable functions you can import in the notebook or other scripts.
- **Simple sanity check** – Run the tiny entry point:
  ```bash
  python main.py
  ```
  You should see the greeting message confirming the environment works.

## ✅ Expected Outcomes

### 01. Agentic RAG
- A working RAG pipeline that retrieves context from a vector store and augments LLM responses.
- An agentic system that can plan, execute, and iterate over multiple LLM calls.
- Clear documentation of your experiments, observations, and any challenges faced.
