# RAG Pipeline

End-to-end Retrieval-Augmented Generation (RAG) implementations covering PDF ingestion, chunking, vector search, and PageIndex vectorless retrieval.

## Tech Stack
- **Orchestration & LLM:** LangChain, Groq
- **Embeddings & Vector Stores:** Sentence-Transformers, FAISS, ChromaDB, PageIndex
- **Document Parsing:** PyPDF, PyMuPDF

## Setup
1. Install dependencies: `pip install -r requirements.txt` (or `uv sync`)
2. Configure `GROQ_API_KEY` in `.env`
3. Run `python app.py` or explore `notebook/` and `PageIndex_Vectorless_RAG.ipynb`.
