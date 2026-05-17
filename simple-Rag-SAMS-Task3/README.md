# RAG

Simple Retrieval-Augmented Generation (RAG) app with:
- Gradio UI for PDF upload + chat
- FastAPI endpoint (`/rag`)
- Optional LangServe routes (`/chain`)
- Chroma persistent vector store

## Requirements

- Python 3.10+
- NVIDIA API key

Create a `.env` file in the project root:

```env
NVIDIA_API_KEY=your_api_key_here
```

## Install

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run

### ) Gradio-only app
```bash
python rag.py
```

## Notes

- Upload a PDF first from the UI before querying `/rag`.
- Chroma data is stored in `./chroma_langchain_db`.
