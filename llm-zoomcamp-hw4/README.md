# Homework 4: RAG Evaluation (LLM Zoomcamp)

This repository contains the solution and documentation for **Homework 4: Evaluation** of the LLM Zoomcamp. 

The primary goal of this module is to measure and compare the retrieval quality of different search strategies—**Keyword (Text) Search**, **Vector Search**, and **Hybrid Search (via Reciprocal Rank Fusion)**—using a ground-truth dataset generated from the course lessons.

---

## 📂 Project Structure

- **[04-evaluation.ipynb](04-evaluation.ipynb)**: The main Jupyter notebook containing the step-by-step implementation, evaluations, and answer validations.
- **[evaluation_utils.py](evaluation_utils.py)**: Helper functions for calculating LLM API costs, parsing structured JSON responses, and running parallel evaluations.
- **[rag_helper.py](rag_helper.py)**: Base RAG pipeline implementation, including search filters, context constructors, and prompt formatting.
- **[download.py](download.py)**: Downloads the local embedding model (`all-MiniLM-L6-v2`) in ONNX format from Hugging Face.
- **[embedder.py](embedder.py)**: Python wrapper around `onnxruntime` to perform local embedding generation using the ONNX model.
- **[ground-truth.csv](ground-truth.csv)**: Pre-generated ground-truth dataset containing 360 student-like questions labeled with their source lesson document.

---

## 🚀 Setup & Installation

The project uses [Astral's `uv`](https://github.com/astral-sh/uv) for fast, reproducible Python environment and dependency management.

### 1. Initialize the Environment
Install all dependencies listed in the [pyproject.toml](pyproject.toml):
```bash
uv sync
```

### 2. Download the Local Embedding Model
Run the download script to retrieve the ONNX model and tokenizer for local vector generation:
```bash
uv run download.py
```
This saves the model files under `./models/Xenova/all-MiniLM-L6-v2/`.

### 3. Set API Credentials
Create a `.env` file in the directory to add your LLM API key:
```env
OPENAI_API_KEY=your-api-key-here
```

---

## 📊 Homework Questions & Answers

Below are the questions from the homework assignment alongside their verified answers and performance metrics.

### Q1. Generating Questions
When generating 5 questions per page for the first 3 lesson pages using `gpt-5.4-mini` and the structured prompt schema:
- **Average Input Tokens per Call**: **`~1,400`** tokens (exact mean: `1353.0` tokens).

### Q2. First Result with Text Search
Using the first question from the ground truth dataset:
> *"What exactly is a retrieval-augmented generation system, and why does it help with answers that the model wouldn't know on its own?"*

Running keyword text search (`text_search`) returns:
- **First Result**: **`01-agentic-rag/lessons/03-rag.md`**

### Q3. First Result with Vector Search
Using the same query above, running local ONNX vector search (`vector_search`) returns:
- **First Result**: **`01-agentic-rag/lessons/01-intro.md`**

> [!NOTE]
> This illustrates why we measure performance across the entire dataset: one search method might rank a specific document better, but we need metrics like Hit Rate and MRR over all questions to know which strategy is globally superior.

### Q4. Evaluating Text Search
Evaluating keyword/text search over the full dataset of 360 ground-truth questions yields:
- **Hit Rate**: **`0.76`** (specifically `0.758`)
- **MRR (Mean Reciprocal Rank)**: `0.59`

### Q5. Evaluating Vector Search
Evaluating vector search using local `all-MiniLM-L6-v2` embeddings yields:
- **MRR (Mean Reciprocal Rank)**: **`0.55`** (specifically `0.548`)
- **Hit Rate**: `0.725`

### Q6. Tuning Hybrid Search
Tuning Hybrid Search (text + vector) with Reciprocal Rank Fusion (RRF) across various `k` parameters:
- **Tested `k` Values**: `1`, `50`, `100`, `200`
- **RRF Performance Summary**:
  | `k` Parameter | MRR |
  | :---: | :---: |
  | **`1`** | **`0.648`** (Best) |
  | `50` | `0.638` |
  | `100` | `0.638` |
  | `200` | `0.638` |

- **Best `k` Parameter**: **`1`**

---

## 📈 Summary of Retrieval Strategy Performance

| Search Strategy | Hit Rate | MRR |
| :--- | :---: | :---: |
| Vector Search (Local ONNX) | `0.725` | `0.549` |
| Text Search (MinSearch) | `0.758` | `0.594` |
| **Hybrid Search (RRF, $k=1$)** | **`0.814`** | **`0.648`** |

---

## 🧪 Evaluation Framework

The project establishes a general evaluation interface for rapid experimentation. To measure any custom retrieval strategy, use the `evaluate` function:

```python
from evaluation_utils import evaluate

def my_custom_search(query):
    # Combine or tune keyword weights, embeddings, or result counts
    ...
    return results

metrics = evaluate(ground_truth, my_custom_search)
print(f"Hit Rate: {metrics['hit_rate']:.3f}, MRR: {metrics['mrr']:.3f}")
```
This allows you to systematically replace guessing with concrete metrics.
