# 📄 Contract Chat Bot

Ask questions about a contract and see which chunks of the document each answer came from.

You upload a PDF or Word contract, it gets split up and indexed, and then a local LLM answers your questions using only what's in that document. By default everything runs on your own machine through Ollama, so the contract never leaves your laptop and there's nothing to pay for.

Built for the NVIDIA DLI workshop on LLM pipelines.

## ✨ What it does

- 💬 Chat with your contract in plain English ("what are the payment terms?", "who can terminate this?")
- 📚 Every answer lists the source chunks (file + chunk number) it was based on
- 📝 One-click summary of the whole document
- 🛡️ A simple guardrail step that flags answers that don't look grounded in the document
- 🔒 Fully local: Ollama for the LLM, ChromaDB for the vectors

## 🏗️ How it works

```
 Gradio UI  ──▶  FastAPI backend  ──▶  LangChain RAG chain  ──▶  Ollama (llama3.2)
                       │
                       ▼
          PDF/DOCX parsing → chunks → embeddings (MiniLM) → ChromaDB
```

1. The document is parsed (PyMuPDF / python-docx) and split into overlapping chunks
2. Chunks are embedded with `all-MiniLM-L6-v2` and stored in ChromaDB
3. For each question, the top matching chunks are pulled and handed to the LLM as context
4. The answer goes through a quick grounding check before it's shown, with its sources

## 🚀 Run it

You need Python 3.10+ (I ran it on 3.13) and [Ollama](https://ollama.com) installed.

```bash
ollama pull llama3.2

cd smart-contract-assistant
pip install -r requirements.txt
python main.py
```

Then open http://localhost:7864, upload a contract (there's a sample in `smart-contract-assistant/uploads/`) and start asking.

The API runs on port 8001 too, with interactive docs at http://localhost:8001/docs.

## 🧰 Built with

LangChain · Ollama · ChromaDB · Sentence Transformers · FastAPI · Gradio

## 📁 More details

Config, API endpoints, troubleshooting and example questions are in [`smart-contract-assistant/README.md`](smart-contract-assistant/README.md), [`QUICKSTART.md`](smart-contract-assistant/QUICKSTART.md) and [`SAMPLE_QUESTIONS.md`](smart-contract-assistant/SAMPLE_QUESTIONS.md).

## 📄 License

MIT
