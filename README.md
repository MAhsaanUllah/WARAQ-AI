<p align="center">
  <img src="assets/COVER.png" alt="Waraq AI — tech stack" width="100%"/>
</p>

<p align="center">
  <b>Waraq AI</b> — Intelligent Document Retrieval with Pinpoint Citations.
</p>

<p align="center">
  <b>Live Demo:</b> <a href="https://waraqai.netlify.app/">https://waraqai.netlify.app/</a>
</p>

<p align="center">
  <a href="#features"><img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white"/></a>
  <a href="#features"><img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white"/></a>
  <a href="#features"><img alt="Qdrant" src="https://img.shields.io/badge/Qdrant-v1.19-EB4D5D"/></a>
  <a href="#features"><img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black"/></a>
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-yellow.svg"/></a>
  <a href="https://waraqai.netlify.app/"><img alt="Deploy" src="https://img.shields.io/badge/deploy-Render-46E3B7?logo=render&logoColor=white"/></a>
</p>

---

## What is Waraq AI?

<img align="left" src="assets/LOGO.png" alt="Waraq AI Logo" width="160" style="margin-right: 20px; margin-bottom: 10px;"/>

Most RAG implementations fail in production: **hallucinated answers, poor recall on exact terms, and citations that can't be verified.** Waraq AI bridges the "toy RAG vs production RAG" gap with a 5-stage pipeline where **every claim traces to a real PDF page + bounding box** — not a made-up source.

<br clear="left"/>

<p align="center">
  <img src="assets/DASHBOARD.png" alt="Waraq AI Dashboard" width="100%"/>
</p>

| | |
|---|---|
| 🎯 **Verifiable answers** | Every answer carries real page numbers + PDF coordinates — no hallucinated sources |
| 🔍 **Hybrid retrieval** | Dense embeddings + sparse BM25 fused with Reciprocal Rank Fusion (RRF) |
| 🎯 **Fused ranking** | Reciprocal Rank Fusion merges dense and keyword results; the top 5 chunks go to the model |
| 🔐 **Multi-tenant SaaS** | Clerk JWT Auth — Strict isolation so users only see their own documents |
| 🛡️ **Local embeddings** | Embeddings run locally via FastEmbed ONNX (no embedding API calls, no PyTorch overhead) |
| 🔑 **Stateless BYOK** | Bring Your Own Key architecture (DeepSeek/Gemini/OpenAI) using local browser storage (Zero API keys stored on backend) |

---

## The 5-Stage Pipeline

1. Smart parsing and chunking: PyMuPDF, page-safe chunks with page number, bounding box and chunk hash.
2. Hybrid indexing: dense bge-small-en-v1.5 plus sparse BM25 in one Qdrant collection.
3. Hybrid retrieval: dense and sparse queries, top 25 fused with Reciprocal Rank Fusion.
4. Top-5 selection: the top 5 chunks of the RRF result go to generation. A cross-encoder reranker is planned but not enabled.
5. Grounded generation: LiteLLM (bring your own key), Markdown answer with real page badges.

---

## Features

### Core RAG
- **Page-boundary-safe chunking** — a chunk never spans two pages, so every citation maps to exactly one page
- **Hybrid search** — dense (bge-small-en-v1.5, 384-d) + sparse (BM25) in one Qdrant collection, fused server-side with RRF
- **Memory-optimized ranking** — results are ranked with Reciprocal Rank Fusion only; a cross-encoder reranker (FlashRank) was left out to stay within the Render 512MB free-tier limit.
- **Auto-Healing Indices** — backend forcefully ensures payload indices exist on startup to prevent `doc_id` Qdrant errors.
- **Deterministic citations** — `page_number` + bounding-box coordinates on every source

### Multi-tenant (Production-Ready)
- **Clerk Auth** — JWT verified against Clerk's JWKS; `user_id` filters every query, upload, and listing.
- **Stateless BYOK Architecture** — Users supply their LLM and Search API keys via the frontend UI. The keys are stored in `localStorage` and sent via HTTP headers/query params. The backend is completely stateless and never saves user API keys to memory, preventing cross-tenant leakage.
- **Abuse Prevention Quotas** — Hardcoded portfolio protections: Max 5 documents per user, max 50 pages per PDF, and max 5MB file size limit to prevent server overload.

### App
- **Notebook-style resources** — select specific documents to chat with (NotebookLM-style scoped search)
- **Web search toggle** — optional Tavily / Brave grounding alongside your docs
- **Streaming answers** — SSE with live status events + citation cards
- **Multi-file Drag & Drop** — batch PDF ingestion with robust React state management

---

## Tech Stack

| Layer | Choice |
|---|---|
| API | FastAPI + Pydantic v2, async throughout |
| Vector DB | Qdrant — named dense + sparse vectors |
| Embeddings | FastEmbed local — `BAAI/bge-small-en-v1.5` (384-d) + BM25 (sparse) |
| Ranking | Reciprocal Rank Fusion (RRF); no cross-encoder on the free tier |
| LLM | LiteLLM — **BYOK**: deepseek / gemini / openai / anthropic / openrouter (`openrouter/auto`) |
| Auth | Clerk (multi-tenant JWT) |
| Frontend | React 19 + Vite |
| Deployment | Render (Backend) + Netlify (Frontend) |

---

## Quickstart (Local Dev)

**Prereqs:** Python 3.11+, Docker (for Qdrant), Node 18+ (frontend), a Clerk app (optional for auth).

```bash
# 1. Vector store
docker compose up -d                 # Qdrant on localhost:6333

# 2. Backend
python -m venv .venv
.venv\Scripts\activate               # or: source .venv/bin/activate
pip install -e ".[dev]"
copy .env.example .env               # fill in LLM key + Clerk secret key

# 3. Run backend
uvicorn app.main:app --reload        # http://localhost:8000/docs

# 4. Frontend (optional)
cd frontend
npm install
npm run dev                          # http://localhost:5173
```

> Without a Clerk secret key, the API returns `401` on protected routes — set
> `WARAQAI_CLERK_SECRET_KEY` in `.env` (or run the tests, which bypass auth).

---

## Testing

```bash
pytest                  # 55 tests — unit + integration against Dockerized Qdrant
```

Integration tests skip cleanly when Qdrant isn't running. Auth is bypassed via a FastAPI dependency override; tenant isolation is covered by dedicated tests (user A can never see user B's documents).

---

## Deployment

Waraq AI deploys as two services: **FastAPI Backend on Render** + **React Frontend on Netlify**, backed by **Qdrant Cloud**.

```
Browser (Netlify)  ──Bearer JWT──▶  Render (FastAPI)  ──▶  Qdrant Cloud
        ▲                                                       │
        └─────────── Clerk (auth) ◀─────────────────────────────┘
```

- [`Dockerfile`](Dockerfile) — Render Backend build instructions
- [`frontend/netlify.toml`](frontend/netlify.toml) — Netlify build + SPA redirect

---

## API Contract

The API is **frozen** in [`docs/api-contract.md`](docs/api-contract.md):

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/upload-doc(s)` | POST | Ingest PDF(s), tagged with the user's `user_id` (Limits enforced) |
| `/api/documents` | GET | List the current user's indexed documents |
| `/api/query` | POST | Hybrid search (RRF) → grounded answer + `sources[]` |
| `/api/stream-query` | GET (SSE) | Streaming answer: `status` → `answer_delta` → `done`. Requires BYOK params (`llm_provider`, `llm_api_key`) |
| `/health` | GET | Liveness + Qdrant connectivity |

Interactive docs at `/docs` (Swagger UI) when the server runs.

---

## Documentation

| File | Purpose |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | The 5-stage pipeline + locked technical decisions |
| [`docs/api-contract.md`](docs/api-contract.md) | Frozen API interface (both app halves build against it) |

**Status: M1–M9 complete.** Next: Multi-turn Chat History.

---

## Project Structure

```
waraq-ai/
├── app/
│   ├── api/routes/rag.py      # all API endpoints
│   ├── core/                  # config, logging, qdrant client, clerk auth
│   ├── models/                # Pydantic v2 schemas
│   └── services/              # ingestion, indexing, retrieval, reranking (pass-through), generation, websearch
├── frontend/                  # React + Vite
├── docs/                      # architecture, contract, deployment
├── tests/                     # 55 tests (unit + integration)
├── assets/                    # brand images (logo, tech-stack diagram)
├── docker-compose.yml         # Qdrant for local dev
├── Dockerfile                 # Render backend deployment
```

---

## Future Architecture & Security Hardening
While the current architecture implements robust baseline security (Stateless BYOK, JWT Auth, Quota limits), the following enterprise-grade hardening steps are planned for future scale:
- **API Key Security (XSS Prevention):** Transition from `localStorage` BYOK to backend AES-256 encrypted storage or HTTP-only secure cookies.
- **LLM Prompt Injection (Data Poisoning):** Integrate LlamaGuard or NeMo Guardrails to detect and block malicious instructions hidden in uploaded PDFs.
- **API Rate Limiting (DDoS Protection):** slowapi rate limiting is already in place. Planned: per-user limits backed by Redis (for example 10 queries per minute) to protect server compute.
- **Malicious File Processing (Zip/PDF Bombs):** Offload PyMuPDF extraction to isolated Serverless functions (AWS Lambda) to prevent memory exhaustion attacks on the main API server.

---

## Roadmap

- [x] **M1** Project scaffold + sync architecture
- [x] **M2** Ingestion engine (pymupdf, page-safe chunking)
- [x] **M3** Hybrid indexing (dense + sparse → Qdrant)
- [x] **M4** Hybrid retrieval (RRF)
- [ ] Cross-encoder reranking (planned, needs more memory than the free tier)
- [x] **M5** FastAPI endpoints (upload / query / SSE)
- [x] **M6** React frontend
- [x] **M7** Notebook/Resources scoped chat (backend done)
- [x] **M8** Clerk multi-tenant auth + deployment configs
- [x] **M9** UI Fixes (Drag & drop), Render Memory Optimization, Auto-Healing DB
- [ ] Multi-turn Chat History
- [ ] OCR for scanned PDFs
- [ ] Document deletion UI

---

## Author

**M. Ahsaan Ullah**  
*Built as a flagship portfolio piece demonstrating full-stack ownership and production-grade AI integration.*

---

## License

MIT — see [LICENSE](LICENSE).
