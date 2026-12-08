# Local AI Agent with LangChain (RAG)

A fully local question-answering agent built with [LangChain](https://www.langchain.com/), [Ollama](https://ollama.com/) and [Chroma](https://www.trychroma.com/). It uses Retrieval-Augmented Generation (RAG) over a CSV of restaurant reviews, so you can ask questions about a pizza restaurant and get answers grounded in the reviews. Nothing leaves your machine.

## How it works

1. `vector.py` loads `realistic_restaurant_reviews.csv`, embeds each review with `mxbai-embed-large`, and stores the vectors in a persistent Chroma database (`chrome_langchain_db/`). It exposes a retriever that returns the top 5 matching reviews.
2. `main.py` starts an interactive loop. For each question it retrieves relevant reviews and passes them to the `llama3.2` model through a LangChain prompt template.

## Prerequisites

- Python 3.10+
- [Ollama](https://ollama.com/download) installed and running

Pull the required models:

```bash
ollama pull llama3.2
ollama pull mxbai-embed-large
```

## Setup

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

```bash
python main.py
```

Type a question (for example, "What do people say about the crust?") and press Enter. Type `q` to quit. The vector database is built on the first run and reused afterwards; delete `chrome_langchain_db/` to rebuild it.

## Project structure

| File | Purpose |
| --- | --- |
| `main.py` | Interactive chat loop and LLM chain |
| `vector.py` | Embeddings, Chroma vector store, and retriever |
| `realistic_restaurant_reviews.csv` | Sample review data |
| `requirements.txt` | Python dependencies |

## Tech stack

LangChain, langchain-ollama, langchain-chroma, pandas, Ollama (llama3.2, mxbai-embed-large)
