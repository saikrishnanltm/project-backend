# CodeSage

Ask questions about any public GitHub repository in plain English and get answers with **clickable citations** to the exact files and lines.

Paste a repo URL, wait for it to be indexed, then ask things like *"Where is authentication handled?"* or *"How does the job queue work?"*. Every answer is checked against the code that was actually retrieved, and carries a confidence label.

- Live app: https://codebase12.app
- Frontend repo: [Frontend-updated](https://github.com/saikrishnanltm/Frontend-updated)

## Features

- **Natural-language Q&A over a repo**, with file and line-range citations
- **Language-aware AST chunking**: one chunk per function, method or class
- **Hybrid retrieval**: dense vector search (ChromaDB) + keyword search (Postgres full-text), merged with Reciprocal Rank Fusion
- **Self-verifying answers**: a LangGraph pipeline checks citations and retries once with a broadened query
- **Async ingestion**: cloning and indexing run in a background worker (Redis + RQ)
- **Multi-tenant**: data is filtered by collection, repo and user
- **API platform**: auth (including Google and GitHub OAuth), API keys, rate limiting, usage-based billing, shareable answer links, conversation history, GitHub webhooks

## Architecture

```mermaid
flowchart LR
    U[User] --> FE[React + Vite frontend]
    FE --> CD[Caddy: HTTPS reverse proxy]
    CD --> API[FastAPI backend]
    API --> PG[(Postgres)]
    API --> RQ[(Redis / RQ queue)]
    RQ --> W[Worker]
    W --> CH[(ChromaDB)]
    W --> PG
    API --> G[LangGraph query pipeline]
    G --> CH
    G --> PG
    G --> LLM[Groq LLM]
```

### Ingestion path

1. `POST /ingest` creates a job and puts it on a Redis queue (RQ).
2. A **worker** picks it up and runs `git clone` on the repository.
3. The **chunkers** split each file into function/class-level chunks (see below).
4. The **indexer** embeds chunks with `sentence-transformers/all-MiniLM-L6-v2` into **ChromaDB**, and stores each chunk's text in **Postgres**, where a generated `tsvector` column with a GIN index powers keyword search.
5. The frontend polls the job until it completes.

Redis is only the job queue. It never talks to GitHub and does not store vectors.

### Query path

```mermaid
flowchart LR
    T[Triage] --> R[Retrieve] --> GN[Generate] --> V[Verify]
    V -- "unverified or empty: retry once" --> R
```

| Node | What it does |
|---|---|
| **Triage** | Classifies the question |
| **Retrieve** | Dense search in Chroma + full-text search in Postgres, fused with RRF |
| **Generate** | The LLM answers using only the retrieved chunks, with citations |
| **Verify** | Checks that every citation points to a retrieved chunk. If the answer is empty although chunks were available, or citations are unverified or hallucinated, it retries retrieval **once** with a broadened query |

Answers carry a confidence label: **high** (verified first time), **medium** (verified only after the broadened retry) or **low** (still unverified, hallucinated or empty after the retry budget is spent).

### Chunking

| Files | Method |
|---|---|
| Python | Built-in `ast` module |
| JS, JSX, TS, TSX, Java, HTML, CSS, SCSS | [tree-sitter](https://tree-sitter.github.io/) grammars (`app/ts_chunker.py`) |
| Anything else (e.g. Go) | Falls back to text splitting, so no file is dropped |

Each chunk stores its file path, line range and qualified name, which is what produces citations like `path/to/file.py:42-78 (ClassName.method)`. tree-sitter is imported lazily, so Python-only repositories never load it.

### Hybrid retrieval

- **Dense**: ChromaDB similarity search, filtered by `collection`, `repo` and `user_id`.
- **Sparse**: Postgres full-text search. Each chunk is a row with a generated `tsvector` column (`'simple'` configuration, so identifiers are not stemmed) and a GIN index, queried with `websearch_to_tsquery` and ranked with `ts_rank_cd`.
- **Fusion**: Reciprocal Rank Fusion, `score = Σ 1 / (k + rank + 1)` with `k = 60` (`RRF_K`).

This replaced an earlier in-process BM25 index that was pickled to disk. Moving the sparse index into Postgres made it durable, shared between the API and the worker, and filterable per user and repo. Note that `ts_rank_cd` is not BM25 (no corpus-wide IDF or length normalisation); RRF with the dense results compensates for this.

## Tech stack

| Area | Tools |
|---|---|
| Backend | Python, FastAPI, LangGraph |
| Retrieval | ChromaDB, Postgres full-text search, sentence-transformers (MiniLM) |
| Chunking | Python `ast`, tree-sitter |
| Queue | Redis, RQ |
| LLM | Groq |
| Frontend | React, Vite |
| Infra | Docker, Docker Compose, Caddy, Azure (Container Registry, VM, Database for PostgreSQL), GitHub Actions |

## Repository layout

```
app/
  main.py              FastAPI app and routes
  graph.py             LangGraph pipeline (triage, retrieve, generate, verify)
  retriever.py         Hybrid retrieval and RRF fusion
  chunker.py           Python AST chunking and chunker dispatch
  ts_chunker.py        tree-sitter chunking for other languages
  indexer.py           Embeds and stores chunks
  jobs.py              Ingestion jobs (RQ)
  chroma_client.py     Chroma client (local-file or networked server mode)
  db.py                Postgres connection and schema
  auth.py, google_oauth.py, github_oauth.py   Authentication
  api_keys.py, ratelimit.py, billing.py       API platform
  repos.py, conversations.py, shares.py       Repos, chat history, shared answers
  github_webhooks.py, email_sender.py         Integrations
  config.py            Settings and environment variables
worker.py              RQ worker entry point
tests/                 Unit tests (e.g. tree-sitter chunker)
Dockerfile
docker-compose.yml     Local dev infrastructure (Postgres, Redis, Chroma)
.github/workflows/     CI/CD (build-and-deploy)
```

## Local development

### Prerequisites

Python 3.11+, Docker, Git.

### 1. Start the infrastructure

```bash
docker compose up -d
```

This starts **Postgres 16**, **Redis 7** and an optional **Chroma** server (port 8001). Chroma is only needed for networked mode, where several workers share one vector store. If `CHROMA_SERVER_HOST` is not set, the app uses the local-file Chroma client and the Chroma container is unused.

### 2. Install and configure

```bash
pip install -r requirements.txt
cp .env.example .env   # then fill in your values
```

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Postgres connection string (defaults to the docker-compose database) |
| `REDIS_URL` | Redis connection string |
| `GROQ_API_KEY` | LLM provider key |
| `EMBEDDING_MODEL` | Defaults to `sentence-transformers/all-MiniLM-L6-v2` |
| `RRF_K` | RRF damping constant, default `60` |
| `CHROMA_SERVER_HOST` | Set only to use networked Chroma |

In production, `DATABASE_URL` and `REDIS_URL` must be set explicitly.

### 3. Run the API and the worker

```bash
uvicorn app.main:app --reload --port 8000
python worker.py        # in a second terminal
```

Interactive API docs are served at `http://localhost:8000/docs`.

### 4. Run the tests

```bash
pytest -q
```

## Deployment

Pushing to `master` triggers the **`build-and-deploy`** GitHub Actions workflow (markdown-only changes are ignored; it can also be run manually):

1. Check out the code and set up Docker Buildx
2. Log in to **Azure Container Registry**
3. Build the image, tag it with the **commit SHA**, and push it (GitHub Actions layer cache enabled)
4. Log in to Azure
5. Run a deploy script on the VM through `az vm run-command`: log in to the registry, update the image tag in the VM's `docker-compose.yml`, `docker compose pull`, `docker compose up -d`, prune old images
6. **Health check**: poll `/health` over HTTPS for up to two minutes; the workflow fails if it never responds

Secrets (registry and Azure credentials) are stored in GitHub Secrets. A `concurrency` group prevents two deployments from running at once.

### Production topology

On the Azure VM, Docker Compose runs five containers: **Caddy**, the **API**, the **worker**, **Redis** and **Chroma**. Only Caddy is exposed to the internet (ports 80 and 443) and obtains and renews HTTPS certificates automatically; everything else is reachable only on the internal Docker network. Postgres runs as a managed **Azure Database for PostgreSQL** server rather than a container.

## Known limitations and next steps

- **Large image (~10.7 GB)** because of ML dependencies, which slows builds and deploys. Planned: CPU-only PyTorch, a slim base image and a multi-stage build.
- **No test job in CI yet.** The workflow deploys without running `pytest`. Planned: a test and lint job that must pass before deploy.
- **No automatic rollback** if the post-deploy health check fails, and no job timeout.
- **Single VM**, so no high availability.
- **`ts_rank_cd` instead of BM25** for the keyword side (see above). Evaluating retrieval quality (recall@k, MRR) against a labelled question set is future work.

## License

Add a license of your choice.
