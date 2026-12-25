<div align="center">

# ✨ DocIntel

**Intelligent document management, hybrid search and cited AI answers**

<p>
  <img src="https://img.shields.io/badge/React_19-20232a?style=for-the-badge&logo=react&logoColor=white" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178c6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/PostgreSQL_16-4169e1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/PyTorch-ee4c2c?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/Docker-2496ed?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
</p>

[Features](#-features) • [UI/UX](#-uiux) • [Workflows](#-algorithm-workflows) • [Quick start](#-getting-started) • [API](#-api-overview) • [Limitations](#-known-limitations)

</div>

---

Upload PDF, DOCX or TXT files, have them classified automatically, search them by meaning and by keyword, and ask questions that are answered with sources.

## 🚀 Features

- **Accounts:** registration and JWT login, with search and retrieval limited to your own documents.
- **Background ingestion:** text extraction, chunking, classification and embedding run in a Celery worker.
- **Classification:** a fine-tuned DistilBERT model assigns one of 7 categories (Technical, Research, Legal, HR, Business, Finance, General).
- **Hybrid search:** pgvector similarity and Postgres full-text search, merged with Reciprocal Rank Fusion and reranked by a cross-encoder.
- **Chat over documents:** answers from a Groq-hosted LLM, with source citations, streaming and saved conversations.
- **Web app:** dashboard, document library, search, chat and analytics pages.

## 🎨 UI/UX

A dark-themed single-page app with a persistent sidebar for moving between sections.

### Screens

| Screen | What you can do |
|---|---|
| 🔐 **Login** | Sign in or register |
| 🏠 **Dashboard** | See document counts, storage used, success rate, categories, recent uploads and quick actions |
| 📄 **Documents** | Drag and drop uploads, filter the list, preview, download, reprocess or delete |
| 🔎 **Document detail** | Inspect classification confidence, processing history, chunks and extracted text |
| 🔍 **Search** | Filter by category, toggle reranking and open the retrieval pipeline panel |
| 💬 **AI Chat** | Stream answers, copy or regenerate them, and rename saved conversations |
| 📊 **Analytics** | Charts and metrics for documents, classifier confidence, retrieval and Q&A |

### User journey

```mermaid
flowchart LR
    A[Sign in] --> B[Dashboard]
    B --> C[Upload]
    C --> D[Track processing]
    D --> E[Search]
    D --> F[Ask AI]
    E --> G[Document detail]
    F --> H[Check sources]
```

### Design principles in the interface

- **Visible progress:** uploads show a spinner and file size, and the document list refreshes while files are processing.
- **Safe actions:** deleting a document asks for confirmation.
- **Helpful empty states:** screens explain what to do when there is no data or no match.
- **Early validation:** unsupported or oversized files are rejected before upload.
- **Transparency:** the search page can show each retrieval stage, its candidate count and the total latency.
- **Consistent status colors:** yellow for pending, blue for processing, green for completed and red for failed.

<!-- Screenshots: save images in docs/screenshots/, then remove these comment markers.
### Preview

| Dashboard | Documents |
|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Documents](docs/screenshots/documents.png) |

| Search | AI Chat |
|---|---|
| ![Search](docs/screenshots/search.png) | ![AI Chat](docs/screenshots/chat.png) |
-->

## 🛠️ Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, Recharts |
| API | FastAPI, SQLAlchemy (async), Pydantic |
| Data | PostgreSQL 16 with pgvector, Redis, MinIO (S3-compatible) |
| Jobs | Celery |
| ML | PyTorch, Transformers, Sentence-Transformers, scikit-learn |
| LLM | Groq API |

## 🧠 Algorithm workflows

### 1. Document ingestion

```mermaid
flowchart TD
    A[Upload file] --> B[Save to object storage, status: pending]
    B --> C[Celery task, status: processing]
    C --> D[Extract text by page]
    D --> E[Chunk into token windows]
    E --> F[Classify with DistilBERT]
    F --> G[Embed all chunks]
    G --> H[(Store chunks and vectors)]
    H --> I[status: completed]
```

An error during extraction, chunking, classification or embedding sets the status to `failed` and records the message.

### 2. Chunking

1. Tokenize each page with the `distilbert-base-uncased` tokenizer.
2. Take windows of 256 tokens, moving forward 206 tokens each time (50 overlap).
3. Never let a chunk cross a page boundary.
4. Store each chunk with its index, page number and token count.

### 3. Classification

1. Join the first 6 chunks (at most 6,000 characters).
2. Tokenize and truncate to 256 tokens, so only the start of the document affects the result.
3. Apply softmax to the 7 output scores.
4. Save the highest-scoring category and its probability.

**Training:** DistilBERT is fine-tuned with batch size 16, learning rate 2e-5, up to 5 epochs, 10% warmup, weight decay 0.01 and early-stopping patience 2.

### 4. Hybrid retrieval

```mermaid
flowchart TD
    Q[Query] --> D[Dense search: cosine similarity, top 30]
    Q --> K[Keyword search: full-text ts_rank_cd, top 30]
    D --> R[Reciprocal Rank Fusion]
    K --> R
    R --> C[Cross-encoder reranking]
    C --> T[Top results]
```

**Reciprocal Rank Fusion** combines the two rankings by position, so their raw scores never need to share a scale:

```
score(chunk) = sum over both lists of 1 / (k + rank),  k = 60
```

A chunk ranked 1st in dense search and 3rd in keyword search scores 1/61 + 1/63 = 0.0323.

**Reranking:** the cross-encoder reads the query and each fused candidate together and sorts them by relevance. Search returns 10 results by default, and chat uses 5. The search API can turn reranking off (`use_reranker: false`) and filter by category or document.

### 5. Question answering (RAG)

```mermaid
flowchart TD
    Q[Question] --> R[Hybrid retrieval, top 5]
    R --> H{Any results?}
    H -- No --> N[Reply: not enough information]
    H -- Yes --> P[Build prompt with numbered sources]
    P --> L[Groq LLM, temperature 0.1, max 800 tokens]
    L --> A[Answer with citations]
    N --> S[(Save conversation)]
    A --> S
```

The prompt tells the model to use only the numbered sources and cite them as [1], [2]. The code does not verify those citations against the answer. Each question is answered independently: earlier messages are saved but not sent to the model.

### Models used

| Purpose | Model |
|---|---|
| Classification | `distilbert-base-uncased` (fine-tuned) |
| Embeddings (384-dim) | `all-MiniLM-L6-v2` |
| Reranking | `cross-encoder/ms-marco-MiniLM-L-6-v2` |

## ⚡ Getting started

### Prerequisites

- Python (a version supported by `torch==2.5.1`, such as 3.11)
- Node.js 20.19+ or 22.12+
- Docker with Docker Compose
- A [Groq API key](https://console.groq.com)

### 1. Clone and start services

```bash
git clone https://github.com/Ammusabu/Doc_intel.git
cd Doc_intel
docker compose up -d
```

| Service | Address |
|---|---|
| PostgreSQL | `localhost:5433` |
| Redis | `localhost:6379` |
| MinIO API / console | `localhost:9000` / `localhost:9001` |

### 2. Set up the backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install pypdf python-docx email-validator "moto[s3]"
cp .env.example .env
```

Edit `backend/.env` and set `GROQ_API_KEY` and `JWT_SECRET_KEY` (generate one with `openssl rand -hex 32`).

```bash
python -m scripts.init_db
python -m scripts.init_storage
```

### 3. Train the classifier (required once)

The API will not start without a trained checkpoint. From the repository root, with the virtual environment active:

```bash
cd ..
python ml_training/prepare_dataset.py
python ml_training/train_classifier.py     # add --force to retrain
```

The model is saved to `backend/ml_models/classifier/`.

### 4. Run the application

Use a separate terminal for each, activating the virtual environment for the first two.

```bash
# API (from backend/)
uvicorn app.main:app --reload

# Worker (from backend/); add --pool=solo on macOS or Windows if it crashes
celery -A worker.celery_app worker --loglevel=info

# Frontend (from frontend/)
npm install
npm run dev
```

Open http://localhost:5173. Interactive API docs are at http://localhost:8000/docs.

## ⚙️ Configuration

| Variable | Description |
|---|---|
| `DATABASE_URL` | Async Postgres connection string |
| `GROQ_API_KEY`, `GROQ_MODEL` | LLM access (see Known limitations) |
| `JWT_SECRET_KEY`, `JWT_ALGORITHM`, `ACCESS_TOKEN_EXPIRE_MINUTES` | Authentication |
| `STORAGE_ENDPOINT_URL`, `STORAGE_ACCESS_KEY`, `STORAGE_SECRET_KEY`, `STORAGE_BUCKET_NAME` | Object storage |
| `REDIS_URL` | Celery broker and result backend |
| `VITE_API_URL` | Frontend API base URL (default `http://localhost:8000/api/v1`) |

## 🔌 API overview

All routes are under `/api/v1`.

| Group | Endpoints |
|---|---|
| Health | `GET /health` |
| Auth | `POST /auth/register`, `POST /auth/login`, `GET /auth/me` |
| Documents | `POST, GET /documents`; `GET, DELETE /documents/{id}`; `GET /documents/{id}/status`, `/chunks`, `/text`, `/download`; `POST /documents/{id}/reprocess` |
| Search | `POST /search` |
| Chat | `POST /chat`, `POST /chat/stream`; `GET /chat/conversations`; `GET, PATCH, DELETE /chat/conversations/{id}` |
| Analytics | `GET /analytics/summary` |
| ML debug | `POST /ml/classify`, `/ml/embed`, `/ml/rerank` |

The maximum upload size is 25 MB.

## 🧪 Testing and evaluation

With the Docker services running and the classifier trained:

```bash
cd backend && pytest
```

From the repository root:

```bash
python ml_training/eval_classifier.py

# These two need the API and worker running
python ml_training/build_retrieval_eval_set.py
python ml_training/eval_retrieval.py
```

## 📁 Project structure

```
Doc_intel/
├── backend/
│   ├── app/          # API, models, repositories, services, ML wrappers
│   ├── worker/       # Celery app and tasks
│   ├── scripts/      # Database and storage setup
│   └── tests/
├── frontend/src/     # Pages, components, context, API client
├── ml_training/      # Dataset preparation, training, evaluation
└── docker-compose.yml
```

## 🚧 Known limitations

- **Classifier training data** is 20 Newsgroups mapped onto the 7 categories. It has no real HR, Finance or Legal classes (for example, "Finance" is built from religion newsgroups), so predictions for those categories are unreliable on real documents.
- **Retrieval metrics** in `eval_retrieval.json` are all 1.0, but come from only 10 queries over a tiny synthetic corpus. They are a smoke test, not a benchmark.
- **DOCX page numbers** are paragraph numbers, because DOCX has no fixed pages.
- **Scanned PDFs** are not supported (no OCR).
- **LLM model:** the Groq calls default to a hardcoded model name, so changing `GROQ_MODEL` may have no effect.
- **Local development only:** CORS allows `http://localhost:5173`, and Docker Compose uses default passwords.
- **Desktop-first layout:** the fixed-width sidebar is not adapted for small screens.
