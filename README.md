# RAG Using LangChain

A Jupyter notebook demonstrating a retrieval-augmented generation (RAG) pipeline:

1. Load text and PDF documents.
2. Split documents into overlapping chunks.
3. Generate embeddings with Sentence Transformers.
4. Persist and retrieve vectors with ChromaDB.
5. Send retrieved context to an OpenAI chat model to generate an answer.

## Requirements

Python and an OpenAI API key are required. Install the notebook dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install jupyter langchain-core langchain-community langchain-text-splitters sentence-transformers chromadb scikit-learn langchain-openai python-dotenv pypdf
```

## Configure

If you do not already have a local `.env`, copy the example and add your API key:

```powershell
if (!(Test-Path .env)) { Copy-Item .env.example .env }
```

Set `OPENAI_API_KEY` in `.env`. Do not commit `.env` or share its contents.

## Add documents and run

Put PDF files in `data/pdfs/`. The notebook also includes a text-file example at `data/Python.txt`.
Run the notebook from this project directory so its relative data paths resolve:

```powershell
jupyter lab RAG_pipeline.ipynb
```

The ChromaDB files are created under `data/vector_store/` and are intentionally excluded from Git. Add your own source documents locally; the PDFs and vector store are not included in this repository.
