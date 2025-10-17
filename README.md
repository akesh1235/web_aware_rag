# Web‑Aware RAG Engine

A production‑ready reference implementation for a **scalable, web‑aware Retrieval‑Augmented Generation (RAG) system**. It asynchronously ingests web content, stores embeddings in a vector database, and serves **grounded, citation‑rich answers** over fast HTTP APIs.

---

## Brief Summary

* **Async ingestion** with Redis + Celery workers
* **Immediate 202** on URL submission; status tracked in SQL metadata store
* **Vector DB**: ChromaDB (embedded or server) for similarity search with metadata filters
* **API**: FastAPI (`/ingest-url`, `/query`, `/status/:id`, `/urls`)
* **Content pipeline**: fetch → clean → chunk → embed → upsert → index
* **Answering**: embed query → retrieve top‑k → compose prompt with citations → LLM generate (OpenAI by default; pluggable)

---

## High‑Level Architecture

![Flow Chart](.\assets\flow_chart.png)

```mermaid
flowchart LR
    %% Layout
    classDef store fill:#fff,stroke:#333,stroke-width:1px
    classDef svc fill:#fff,stroke:#333,stroke-width:1px,rx:6,ry:6

    %% Clients & API
    C[Client]:::svc
    A[FastAPI]:::svc

    %% Infra & services
    R1[Redis]:::store
    W[Celery Workers]:::svc
    E[Embedder]:::svc
    SQL[SQL Metadata Store]:::store
    V[Chroma DB]:::store
    R2[Redis]:::store
    L[LLM]:::svc

    %% Client <-> API
    C -- "POST /ingest-url" --> A
    A -- "ack 202 + jobId" --> C
    C -- "POST /query" --> A
    A -- "JSON with citations" --> C

    %% Ingestion path
    A -- "enqueue" --> R1
    R1 -- "job" --> W
    W -. "Fetch, clean,\nchunk & embed" .-> E
    E -. "vectors" .-> V
    W -. "metadata" .-> SQL

    %% Query path
    A -- "enqueue\n[to avoid rate limiting]" --> R2
    R2 -- "Semantic Search" --> V
    V -- "Context" --> L
    L --> A
```

### Sequence: Ingestion


![Sequence Diagram](.\assets\sequence_chart.png)
```mermaid
sequenceDiagram
    participant C as Client
    participant A as FastAPI
    participant R as Redis
    participant W as Worker
    participant Q as ChromaDB
    participant S as SQL Store
    C->>A: POST /ingest-url {url}
    A->>S: insert url,status=pending
    A->>R: enqueue(jobId)
    A-->>C: 202 Accepted {jobId}
    R->>W: deliver(jobId)
    W->>Q: upsert(embeddings)
    W->>S: status=completed, meta
```

---

## Technology Stack with Reasoning

### Core Framework & API
* **FastAPI** - Modern, fast Python web framework with automatic OpenAPI docs, type hints, and async support. Chosen over Flask/Django for better performance, built-in validation, and excellent developer experience.

### Task Queue & Background Processing
* **Celery + Redis** - Robust distributed task queue system with built-in retries, backoff strategies, and monitoring. Redis serves as both message broker and result backend. Chosen over RQ/Dramatiq for enterprise-grade features and horizontal scalability.

### Vector Database
* **ChromaDB** - Lightweight vector store with excellent local development experience and metadata filtering. Chosen over Qdrant/Weaviate for simplicity and ease of deployment. Can scale to Chroma server mode for production.

### Relational Database
* **PostgreSQL** - Production-grade relational database for metadata, job tracking, and multi-tenancy. Chosen over SQLite for concurrent writes, advanced indexing, and enterprise features. SQLite remains viable for local development.

### Web Content Extraction
* **trafilatura** - Specialized library for clean text extraction from HTML. Chosen over BeautifulSoup/Scrapy for better content quality and built-in language detection. Falls back to readability-lxml for edge cases.

### Embeddings & LLM
* **OpenAI text-embedding-3-large** - State-of-the-art embedding model with 3072 dimensions for high-quality semantic search. Chosen for accuracy and API reliability.
* **OpenAI gpt-4o-mini** - Cost-effective LLM for answer generation. Chosen over larger models for speed and cost efficiency while maintaining quality.

### Data Validation & ORM
* **Pydantic** - Runtime type validation and serialization. Chosen for automatic API validation and clear error messages.
* **SQLAlchemy** - Mature Python ORM with excellent PostgreSQL support. Chosen over raw SQL for maintainability and database abstraction.

### Justifications for Design Choices

**Why async-first architecture?**
- Handles concurrent URL ingestion and queries efficiently
- Better resource utilization for I/O-bound operations (web scraping, API calls)
- Scales horizontally with multiple worker processes

**Why separate vector and relational stores?**
- ChromaDB optimized for similarity search and metadata filtering
- PostgreSQL handles complex queries, transactions, and relational integrity
- Clear separation of concerns enables independent scaling

**Why background job processing?**
- Web scraping is slow and unreliable - async processing prevents API timeouts
- Retry mechanisms handle transient failures (network issues, rate limits)
- Queue-based architecture enables horizontal scaling of workers

**Why metadata in both stores?**
- ChromaDB metadata enables fast vector filtering by site, language, date
- PostgreSQL provides ACID guarantees for job status and user data
- Dual storage pattern common in production RAG systems

---

## Data Model

### Entities

* **urls**: one row per submitted URL (idempotency via URL hash)
* **ingestions**: one row per processing attempt (status, timings, errors)
* **documents**: normalized page record (title, lang, site, canonical_url)
* **chunks**: text segments with stable chunk_ids and offsets
* **vectors**: stored in Chroma; metadata mirrors chunk metadata for filtering

### ER Diagram

```mermaid
erDiagram
    urls ||--o{ ingestions : has
    documents ||--o{ chunks : contains
    chunks ||--o{ vectors : embeds

    urls {
      uuid id PK
      text url UNIQUE
      text url_hash UNIQUE
      timestamptz created_at
      timestamptz updated_at
      jsonb submit_meta
    }
    ingestions {
      uuid id PK
      uuid url_id FK
      text status  "pending|running|completed|failed"
      timestamptz started_at
      timestamptz finished_at
      text error
      int http_status
      int content_bytes
      int chunk_count
    }

```

### Minimal SQL DDL (SQLite)

```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE urls (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  url TEXT NOT NULL UNIQUE,
  url_hash TEXT NOT NULL UNIQUE,
  submit_meta JSONB DEFAULT '{}'::jsonb,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE ingestions (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  url_id UUID REFERENCES urls(id) ON DELETE CASCADE,
  status TEXT NOT NULL CHECK (status IN ('pending','running','completed','failed')),
  started_at TIMESTAMPTZ,
  finished_at TIMESTAMPTZ,
  error TEXT,
  http_status INT,
  content_bytes INT,
  chunk_count INT
);

-- helper index examples
CREATE INDEX ON ingestions(url_id);
```

---

## API Design

### Auth

* Local/dev: optional API token via `X-API-Key` header.

### 1) Ingest URL

`POST /ingest-url`

**Body**

```json
{ "url": "https://nordvpn.com/blog/vpn-for-ipad/", "force": false, "tags": ["news","security"] }
```

* `force`: re‑ingest even if URL seen before (creates a new `ingestions` attempt)
* `tags`: stored in `submit_meta`

**Responses**

* `202 Accepted`

```json
{ "job_id": "1e7c...", "url_id": "a9c1...", "status_url": "/status/1e7c..." }
```

* `400` invalid URL

**cURL**

```bash
curl -X POST http://localhost:8000/ingest-url \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://nordvpn.com/blog/vpn-for-ipad/"}'
```

### 2) Check Status

`GET /status/{job_id}`

**Response**

```json
{
  "job_id": "...",
  "status": "completed",
  "metrics": {"chunk_count": 23, "content_bytes": 41234},
  "url": "https://...",
  "errors": null
}
```

### 3) List URLs

`GET /urls?status=completed&limit=50&offset=0`

**Response**

```json
{"items":[{"url":"https://...","last_status":"completed","last_ingested_at":"2025-10-15T10:00:00Z"}],"total":1}
```

### 4) Query

`POST /query`

**Body**

```json
{
  "query": "What are the main findings?",
  "top_k": 8,
  "filters": {"site": ["nordvpn.com"], "lang": ["en"]},
  "answer": {"max_tokens": 400, "temperature": 0.2}
}
```

**Response**

```json
{
  "answer": "...grounded summary...",
  "citations": [
    {"url":"https://...","title":"...","chunk_id":"...","text":"snippet..."}
  ],
  "latency_ms": 312
}
```

**cURL**

```bash
curl -X POST http://localhost:8000/query \
  -H 'Content-Type: application/json' \
  -d '{"query":"Summarize the intro article","top_k":5}'
```

---

## Retrieval & Answering

* **Chunking**: Recursive token‑aware splitter (target 800 tokens, 100 overlap); keeps headings as hard boundaries when possible.
* **Embedding**: default OpenAI `text-embedding-3-large` (configurable via env). Store vectors + metadata in Chroma collection `chunks_v1`.
* **ANN Search**: cosine similarity (or selected metric) `top_k` with metadata filters from `filters`.
* **Re‑ranking (optional)**: cross‑encoder (e.g., `bge-reranker-base`) if enabled.
* **Cited Generation**: build prompt with numbered citations; temperature ~0.2.
* **Safety**: return "insufficient context" if no chunk exceeds similarity threshold.

---

## Observability & Reliability

* **Retries**: Celery exponential backoff for transient fetch/embedding errors.
* **Dedup**: `urls.url_hash` (normalized URL) + `documents.checksum` to skip redundant upserts.
* **Logs**: JSON structured logs (uvicorn + workers).
* **Rate Limits**: token bucket by API key (e.g., 60 req/min);

---

## Security

* **Allowlist** and **robots.txt** respect (configurable).
* **HTML sanitization** and **URL fetch** with timeouts & redirect caps.
* **Key management** via env and Docker secrets.
* **CORS** configurable for browser clients.

---

## Repo Layout

```
web-aware-rag/
├─ api/
│  ├─ main.py               # FastAPI app & routers
│  ├─ deps.py               # auth, settings
│  ├─ schemas.py            # pydantic models
│  └─ routers/
│     ├─ ingest.py
│     ├─ query.py
│     ├─ status.py
│     └─ urls.py
├─ core/
│  ├─ config.py             # settings via pydantic
│  ├─ logging.py
│  ├─ chunking.py
│  ├─ embedding.py          # provider interface
│  ├─ llm.py                # provider interface
│  ├─ extractor.py          # trafilatura wrapper
│  └─ retrieval.py
├─ workers/
│  ├─ celery_app.py
│  └─ tasks.py
├─ db/
│  ├─ models.py             # SQLAlchemy ORM
│  ├─ session.py
│  └─ migrations/           # Alembic
├─ vector/
│  ├─ chroma_client.py
│  └─ __init__.py
├─ tests/
│  ├─ test_ingest.py
│  ├─ test_query.py
│  └─ fixtures.py
├─ docker/
│  └─ Dockerfile
├─ docker-compose.yml
├─ requirements.txt
├─ .env.example
└─ README.md
```

---

## Configuration

Create `.env` from example:

```dotenv
# .env.example
# API
API_HOST=0.0.0.0
API_PORT=8000
API_KEY=
CORS_ORIGINS=*

# Redis / Celery
REDIS_URL=redis://redis:6379/0
CELERY_BROKER_URL=${REDIS_URL}
CELERY_RESULT_BACKEND=${REDIS_URL}

# Database
DATABASE_URL=postgresql+psycopg2://postgres:postgres@postgres:5432/rag
# For local quickstart: sqlite+aiosqlite:///./rag.db


# Chroma
CHROMA_HOST=chroma
CHROMA_PORT=8000
CHROMA_COLLECTION=chunks_v1

# Embeddings & LLM
OPENAI_API_KEY=
OPENAI_BASE_URL=https://api.openai.com/v1
EMBEDDING_MODEL=text-embedding-3-large
LLM_MODEL=gpt-4o-mini
MAX_TOKENS=400
TEMPERATURE=0.2

# Fetch limits
FETCH_TIMEOUT_SECONDS=20
MAX_PAGE_BYTES=5242880
```

---

## Docker Compose

```yaml
version: '3.8'
services:
  api:
    build:
      context: .
      dockerfile: docker/Dockerfile
    env_file: .env
    ports:
      - "8000:8000"
    depends_on:
      - redis
      - chroma
      - postgres
    command: uvicorn api.main:app --host 0.0.0.0 --port 8000 --workers 2

  worker:
    build:
      context: .
      dockerfile: docker/Dockerfile
    env_file: .env
    depends_on:
      - redis
      - chroma
      - postgres
    command: celery -A workers.celery_app.celery worker -Q ingest -l info -c 2

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

  chroma:
    image: ghcr.io/chroma-core/chroma:latest
    ports:
      - "8001:8000"
    environment:
      - IS_PERSISTENT=TRUE
    volumes:
      - chroma_data:/chroma/.chroma/index

  postgres:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: rag
    ports: ["5432:5432"]
    volumes:
      - pg_data:/var/lib/postgresql/data

volumes:
  chroma_data:
  pg_data:
```

### `docker/Dockerfile`

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
ENV PYTHONUNBUFFERED=1
```

### `requirements.txt`

```
fastapi
uvicorn[standard]
pydantic
sqlalchemy
alembic
redis
celery
chromadb
trafilatura
httpx
python-dotenv
orjson
psycopg2-binary
```

---

## Key Implementation Sketches

### FastAPI Router: Ingest

```python
# api/routers/ingest.py
# Accepts a URL, creates/looks up a URL record, enqueues an async ingest job,
# and immediately returns a 202 with the job and URL identifiers.
@router.post("/ingest-url", response_model=IngestAck, status_code=202)
async def ingest_url(req: IngestRequest, db=Depends(get_session)):
    url_norm = normalize_url(req.url)
    url_row = get_or_create_url(db, url_norm, submit_meta={"tags": req.tags})
    job_id = enqueue_ingest(url_row.id, force=req.force)
    return {"job_id": job_id, "url_id": str(url_row.id), "status_url": f"/status/{job_id}"}
```

### Celery Task

```python
# workers/tasks.py
# Background worker task that fetches, cleans, chunks, embeds, and upserts
# vectors for a given URL, recording progress and metrics along the way.
@celery.task(name="ingest.url", queue="ingest", bind=True, autoretry_for=(Exception,), retry_backoff=True, max_retries=5)
def ingest_url_task(self, url_id: str):
    db = Session()
    mark_running(db, url_id)
    url, doc = fetch_and_extract(db, url_id)      # trafilatura + headers
    chunks = chunk_text(doc.text)
    vectors = embed_chunks(chunks)                 # provider interface
    upsert_vectors(vectors, payload=chunk_payloads(chunks))
    update_metrics(db, url_id, chunk_count=len(chunks))
    mark_completed(db, url_id)
```

### Query Flow

```python
# api/routers/query.py
# Embeds the user query, retrieves top-k similar chunks from the vector store,
# composes a grounded context, and asks the LLM to generate a cited answer.
@router.post("/query", response_model=QueryResponse)
async def query(req: QueryRequest):
    q_vec = embed_query(req.query)
    hits = chroma_search(q_vec, top_k=req.top_k, filters=req.filters)
    context = build_citation_context(hits)
    answer = llm_generate(req.query, context, max_tokens=req.answer.max_tokens)
    return {"answer": answer.text, "citations": context.citations, "latency_ms": answer.latency}
```

---

## Setup & Run

### 1) Clone & Configure

```bash
git clone https://github.com/akesh1235/web-aware-rag.git
cd web-aware-rag
cp .env.example .env
$EDITOR .env  # add your keys
```

### 2) Start Stack

```bash
docker compose up --build
```

Open **[http://localhost:8000/docs](http://localhost:8000/docs)** for interactive Swagger.

### 3) Try It

```bash
curl -X POST localhost:8000/ingest-url -H 'Content-Type: application/json' \
  -d '{"url":"https://www.example.com/"}'
# -> returns { job_id, url_id }

curl localhost:8000/status/<job_id>

curl -X POST localhost:8000/query -H 'Content-Type: application/json' \
  -d '{"query":"What is this about?", "top_k":5}'
```

---

## Testing

```bash
pytest -q
```

* unit tests for chunking, embedding adapters, and query ranking
* integration test that runs a fake fetcher on sample HTML and ensures end‑to‑end ingestion

---

## Design Notes & Trade‑offs

* **Why Celery over RQ/Dramatiq?** richer retry/backoff out‑of‑box, wide ecosystem, can scale horizontally.
* **Why Chroma?** simple to run (embedded or server), good metadata filtering, persistent local store; great for dev and can scale via server.
* **Long‑running pages**: timeouts + streaming fetch planned; current impl fetches full HTML first.
* **Freshness**: optional scheduler for periodic re‑ingest using `Last-Modified`/ETag.
* **Cost & latency**: cache embeddings; batch encode chunks; use compact metadata in Chroma.

---

## Future Enhancements

* Scheduled recrawls with staleness policy
* Sitemap & RSS ingestion endpoints
* Hybrid search (BM25 + vectors via Chroma + text index)
* Re‑ranking with cross‑encoders for precision@k
* Multi‑tenant RBAC & per‑tenant limits
* HTML snapshots & diff‑aware re‑chunking
* Guardrails: source‑required answers with abstention
* **Graph-based Chat with LangGraph and Advanced RAG**: Multi-step reasoning with tools (calendar, calculator, internal APIs, web search) for complex queries requiring planning and tool use

### Advanced RAG Techniques for Enhanced Output

* **Query Expansion & Rewriting**: Generate multiple query variations and combine results for better recall
* **Contextual Compression**: Use LLM to compress retrieved chunks while preserving key information
* **Multi-Query Retrieval**: Run parallel searches with different query formulations and merge results
* **Parent Document Retrieval**: Retrieve parent documents when child chunks are relevant for broader context
* **Adaptive Retrieval**: Dynamically adjust `top_k` based on query complexity and retrieved content quality
* **Iterative Refinement**: Multi-round retrieval where follow-up queries refine based on initial results
* **Semantic Chunking**: Use LLM to create semantically coherent chunks instead of fixed-size splitting
* **Query-Aware Chunking**: Split documents based on potential query patterns and topics
* **Retrieval-Augmented Generation with Citations**: Enhanced citation tracking and source verification
* **Confidence Scoring**: Rate retrieval quality and answer confidence to trigger re-retrieval or human review

---

## License

MIT © You
