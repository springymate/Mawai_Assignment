# AI-Powered Document Assistant

A production-ready **RAG (Retrieval-Augmented Generation)** application: upload PDFs, ask questions, and get **grounded answers with citations**. Includes a React web UI, REST API, hybrid search, optional reranking, streaming (SSE), and pluggable **OpenAI** or **Ollama** backends.

Built for the **Mawai Assignment** — FastAPI, LangGraph, ChromaDB, and a layered architecture suitable for extension.

---

## Screenshots

| Upload & document library | Chat with citations | API documentation |
|---|---|---|
| ![Upload documents](docs/screenshots/01-upload-documents.png) | ![Chat with citations](docs/screenshots/02-chat-with-citations.png) | ![Swagger API docs](docs/screenshots/03-api-docs.png) |

**Live URLs (after starting the server):**

- Web UI: [http://localhost:8000](http://localhost:8000)
- Swagger: [http://localhost:8000/docs](http://localhost:8000/docs)
- Health: [http://localhost:8000/health](http://localhost:8000/health)

---

## Features

| Area | Capabilities |
|------|----------------|
| **Ingest** | Multi-PDF upload, PyMuPDF + pypdf parsing, recursive chunking with overlap |
| **Retrieval** | ChromaDB vectors + BM25 hybrid search (RRF fusion) |
| **Quality** | Cross-encoder reranking (optional), citation snippets with page numbers |
| **LLM** | OpenAI or local **Ollama** via provider abstraction |
| **UX** | React SPA (no build step), dark/light theme, streaming answers |
| **API** | `/upload`, `/chat` (sync + SSE), `/documents`, `/health` |
| **Ops** | Structured JSON logs, request IDs, Docker + docker-compose, pytest CI |

---

## Tech stack

| Layer | Technology |
|-------|------------|
| API | **FastAPI**, **Uvicorn**, Pydantic v2 |
| Orchestration | **LangGraph** (rewrite → retrieve → rerank → generate) |
| Vector DB | **ChromaDB** (persistent, embedded) |
| Embeddings | **sentence-transformers** (default) or OpenAI |
| LLM | **OpenAI** or **Ollama** (httpx REST client) |
| Hybrid search | **rank-bm25** + dense retrieval, RRF |
| Reranking | **cross-encoder/ms-marco-MiniLM-L-6-v2** |
| PDF | **PyMuPDF**, pypdf fallback |
| Frontend | React 18 (ESM + Tailwind CDN) |
| Tests | pytest, httpx TestClient, fake providers |
| Deploy | Docker multi-stage build, GitHub Actions CI |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Web UI (React)  +  FastAPI  +  Middleware (request-id)     │
└────────────┬───────────────────────────────┬────────────────┘
             │                               │
      POST /upload                     POST /chat (SSE)
             │                               │
             ▼                               ▼
    DocumentProcessor                  RAGPipeline
    parse → chunk → embed              hybrid → rerank → LLM
             │                               │
             └───────────┬───────────────────┘
                         ▼
              ChromaDB + BM25 + Memory
                         ▼
                 OpenAI / Ollama
```

---

## Prerequisites

- **Python 3.11+** (recommended)
- **Ollama** (optional, for free local LLM) — [https://ollama.com](https://ollama.com)
- **OpenAI API key** (optional, if `LLM_PROVIDER=openai`)

---

## Quick start (local)

### 1. Clone and install

```bash
git clone https://github.com/<your-username>/Mawai_Assignment.git
cd Mawai_Assignment

python3.11 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

pip install -r requirements.txt
cp .env.example .env
```

### 2. Configure `.env`

**Option A — Ollama (free, no API key)**

```env
LLM_PROVIDER=ollama
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3.2:latest       # must match `ollama list`
```

Pull the model first:

```bash
ollama pull llama3.2
ollama list                        # use an exact name from this list
```

**Option B — OpenAI**

```env
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-...
LLM_MODEL=gpt-4o-mini
```

Embeddings work locally by default (`EMBEDDING_PROVIDER=sentence-transformers`) — no key required for indexing.

### 3. Run the server

```bash
python3 -m uvicorn app.main:app --reload --port 8000
```

> Use `python3 -m uvicorn` (not bare `uvicorn`) so the **virtualenv** Python is used.  
> After changing `.env`, **restart** the server completely (`Ctrl+C` then start again). `--reload` does not reload environment variables.

### 4. Use the app

1. Open [http://localhost:8000](http://localhost:8000)
2. Upload one or more PDFs
3. Ask a question in the chat panel (streaming is on by default)

---

## Quick start (Docker)

```bash
cp .env.example .env
# Edit .env (OpenAI key or Ollama settings)

docker compose up --build
```

**With Ollama in Docker:**

```bash
# In .env: LLM_PROVIDER=ollama, OLLAMA_BASE_URL=http://ollama:11434
docker compose --profile ollama up --build
docker compose exec ollama ollama pull llama3.2
```

---

## API overview

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Liveness + provider info |
| `POST` | `/upload` | Upload PDF(s) (`multipart/form-data`) |
| `GET` | `/documents` | List indexed documents |
| `DELETE` | `/documents/{id}` | Remove a document |
| `POST` | `/chat` | Ask a question (set `"stream": true` for SSE) |
| `DELETE` | `/chat/{session_id}` | Clear session memory |

**Example — chat**

```bash
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"question": "What is sliding window memory?", "session_id": "demo-1"}'
```

Full interactive docs: **http://localhost:8000/docs**

---

## Configuration

Copy `.env.example` → `.env`. Important variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `LLM_PROVIDER` | `openai` | `openai` or `ollama` |
| `OLLAMA_MODEL` | `llama3.2` | Must exist in `ollama list` |
| `EMBEDDING_PROVIDER` | `sentence-transformers` | Local embeddings |
| `CHROMA_PERSIST_DIR` | `./data/chroma` | Vector store path |
| `HYBRID_SEARCH_ENABLED` | `true` | BM25 + dense fusion |
| `RERANK_ENABLED` | `true` | Cross-encoder rerank |
| `AUTH_ENABLED` | `false` | Set `true` + `API_KEYS` for production |

Never commit `.env` — it is listed in `.gitignore`.

---

## Project structure

```
app/
├── api/           # FastAPI routes (upload, chat, health)
├── core/          # Config, logging, security, exceptions
├── graph/         # LangGraph workflow
├── models/        # Pydantic schemas
├── services/      # RAG pipeline, embeddings, LLM, vector store
├── web/           # React SPA (index.html)
└── main.py
tests/             # pytest suite
docs/screenshots/  # README images
```

---

## Testing

```bash
source .venv/bin/activate
pytest -q
```

Tests use **fake LLM/embedding providers** — no API keys or network required.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `ModuleNotFoundError` | Activate `.venv` and run `python3 -m uvicorn ...` |
| `Address already in use` | `lsof -i :8000` then `kill <PID>`, or use `--port 8001` |
| Ollama `404` on `/api/chat` | Model name wrong — run `ollama list` and set `OLLAMA_MODEL` to an exact name, then **restart** the API |
| `python: command not found` | Use `python3` instead of `python` |
| Slow first request | First run downloads embedding/reranker models (~80–90 MB each) |

---

## Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit: AI Document Assistant RAG app"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Create an empty repository on GitHub first, then replace `<your-username>` and `<repo-name>`.

---

## License

MIT (or your chosen license — update this section if needed).

---

## Author

**Yash** — Mawai Assignment submission.
