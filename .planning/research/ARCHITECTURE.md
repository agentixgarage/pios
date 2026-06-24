# Architecture Research

**Domain:** Local-first desktop document intelligence (pipeline + search)
**Researched:** 2026-06-24
**Confidence:** MEDIUM (IPC and pipeline patterns verified against real Tauri v2 + Python sidecar implementations; hybrid search SQL verified against sqlite-vec author's blog; memory constraints derived from industry practice, not benchmarks on this specific hardware)

---

## Standard Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                     DESKTOP SHELL (Tauri v2)                        │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │              SvelteKit / Svelte 5 WebView                    │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────┐   │   │
│  │  │  Browse  │  │  Search  │  │Dashboard │  │  Settings │   │   │
│  │  └──────────┘  └──────────┘  └──────────┘  └───────────┘   │   │
│  │       │              │              │               │        │   │
│  │       └──────────────┴──────────────┴───────────────┘        │   │
│  │                      HTTP fetch (:8765)                       │   │
│  └───────────────────────────┬──────────────────────────────────┘   │
│                              │ Tauri IPC (invoke/emit/channels)      │
│  ┌───────────────────────────┴──────────────────────────────────┐   │
│  │                  Rust Core (src-tauri)                        │   │
│  │  • Spawn/kill Python sidecar (shell plugin)                   │   │
│  │  • Forward HTTP to localhost:8765                             │   │
│  │  • Emit indexing progress events to frontend                  │   │
│  │  • File system permissions, tray icon, window management      │   │
│  └───────────────────────────┬──────────────────────────────────┘   │
│         stdin/stdout lifecycle│  HTTP REST + SSE (:8765)            │
└───────────────────────────────┼─────────────────────────────────────┘
                                │
┌───────────────────────────────┴─────────────────────────────────────┐
│                   PYTHON SIDECAR (FastAPI)                           │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │                    API Layer (FastAPI)                        │    │
│  │  POST /index/scan   GET /search   GET /docs   GET /status    │    │
│  └──────────────────────────┬──────────────────────────────────┘    │
│                             │                                        │
│  ┌──────────────────────────┴──────────────────────────────────┐    │
│  │                Pipeline Coordinator (asyncio)                 │    │
│  │  ┌────────────┐   bounded Queue   ┌─────────────────────┐   │    │
│  │  │  Watcher   │ ──────────────→   │  Stage Workers      │   │    │
│  │  │ (watchdog) │                   │  (Semaphore-gated)  │   │    │
│  │  └────────────┘                   └─────────────────────┘   │    │
│  └──────────────────────────────────────────────────────────────┘    │
│                                                                       │
│  ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐  │
│  │ Extract │ │   OCR    │ │Classify  │ │  Entity  │ │  Index   │  │
│  │ (text)  │ │(EasyOCR) │ │(keyword  │ │ Extract  │ │(FTS5 +   │  │
│  │MarkItDn │ │          │ │/LLM opt) │ │ (regex/  │ │ sqlite-  │  │
│  │PyMuPDF  │ │          │ │          │ │  LLM)    │ │  vec)    │  │
│  └────┬────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘  │
│       └───────────┴────────────┴────────────┴─────────────┘         │
│                                │                                      │
│  ┌─────────────────────────────┴──────────────────────────────────┐  │
│  │                    Storage Layer                                 │  │
│  │  ┌────────────────────────┐    ┌────────────────────────────┐  │  │
│  │  │      SQLite (WAL)      │    │     sqlite-vec (vec0)      │  │  │
│  │  │  • documents           │    │  • doc_embeddings          │  │  │
│  │  │  • pipeline_jobs       │    │    float[384]              │  │  │
│  │  │  • entities            │    │    (MiniLM-L6-v2)          │  │  │
│  │  │  • settings            │    └────────────────────────────┘  │  │
│  │  │  • fts_documents (FTS5)│                                     │  │
│  │  └────────────────────────┘                                     │  │
│  └─────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Responsibility | Communicates With |
|-----------|----------------|-------------------|
| SvelteKit WebView | All UI — browse, search, dashboard, settings | Tauri Rust core (invoke/listen), Python via HTTP |
| Tauri Rust Core | Sidecar lifecycle (spawn/kill), native OS permissions, window/tray, event relay | SvelteKit (events/channels), Python sidecar (stdin/stdout + HTTP proxy) |
| FastAPI layer | REST endpoints for search, document listing, scan trigger, status | SvelteKit (HTTP), Pipeline Coordinator (internal) |
| Pipeline Coordinator | Owns the job queue, dispatches stage workers, enforces concurrency limits, emits progress | FastAPI (status), all stage workers |
| Watcher (watchdog) | Filesystem monitoring — created/modified/deleted events, debounce, enqueue | Pipeline Coordinator (asyncio Queue) |
| Extract worker | Text extraction: MarkItDown primary → PyMuPDF → python-docx/openpyxl fallbacks | SQLite (write extracted text + stage advance) |
| OCR worker | Scanned document OCR: EasyOCR locally; cloud vision as opt-in fallback | SQLite (write OCR text + stage advance) |
| Classify worker | Document type classification (rule-based keyword match; LLM opt-in later) | SQLite (write classification + stage advance) |
| Entity Extract worker | Regex + rule-based entity extraction (names, dates, amounts, PAN, policy numbers) | SQLite (write entities + stage advance) |
| Index worker | FTS5 content row upsert + embedding generation + sqlite-vec upsert | SQLite + sqlite-vec (final stage) |
| SQLite (WAL) | All structured data: documents, job state, entities, FTS5 index, settings | All Python workers (read/write) |
| sqlite-vec (vec0) | Vector embeddings for semantic search (same SQLite file or attached DB) | Index worker (write), Search (read) |

---

## Recommended Project Structure

```
pios/
├── apps/
│   └── desktop/                    # Tauri + SvelteKit desktop app
│       ├── src/                    # SvelteKit frontend
│       │   ├── lib/
│       │   │   ├── api/            # HTTP client wrappers (fetch to :8765)
│       │   │   ├── components/     # UI components (document card, search bar)
│       │   │   ├── stores/         # Svelte stores (search results, indexing status)
│       │   │   └── types/          # Shared TypeScript types
│       │   └── routes/             # SvelteKit page routes (+page.svelte)
│       └── src-tauri/              # Rust core
│           ├── src/
│           │   ├── lib.rs          # App setup, sidecar spawn, event relay
│           │   └── commands.rs     # Tauri commands (if any direct Rust logic)
│           ├── capabilities/       # Permission definitions
│           └── tauri.conf.json     # externalBin sidecar config
│
├── backend/
│   ├── main.py                     # FastAPI app entrypoint + uvicorn startup
│   ├── api/
│   │   ├── routes/
│   │   │   ├── documents.py        # GET /docs, GET /docs/{id}
│   │   │   ├── search.py           # GET /search?q=&mode=hybrid|fts|vec
│   │   │   ├── index.py            # POST /index/scan, GET /index/status
│   │   │   └── health.py           # GET /health (startup probe for Tauri)
│   │   └── models.py               # Pydantic response models
│   │
│   ├── core/
│   │   ├── pipeline/
│   │   │   ├── coordinator.py      # asyncio pipeline: queue, semaphore, dispatch
│   │   │   ├── job_store.py        # SQLite job CRUD (aiosqlite)
│   │   │   └── watcher.py          # watchdog Observer + debounce + enqueue
│   │   │
│   │   ├── extractors/
│   │   │   ├── base.py             # ExtractorBase ABC
│   │   │   ├── markitdown.py       # MarkItDown wrapper
│   │   │   ├── pymupdf.py          # PyMuPDF fallback for PDFs
│   │   │   ├── office.py           # python-docx / openpyxl
│   │   │   └── ocr.py              # EasyOCR wrapper, cloud vision stub
│   │   │
│   │   ├── classifiers/
│   │   │   ├── base.py
│   │   │   ├── keyword_classifier.py   # Rule-based (fast, no model)
│   │   │   └── llm_classifier.py       # LLM-based (lazy load, opt-in)
│   │   │
│   │   ├── entity_extraction/
│   │   │   ├── base.py
│   │   │   ├── regex_extractor.py      # PAN, dates, amounts, policy numbers
│   │   │   └── llm_extractor.py        # LLM entity extraction (lazy, opt-in)
│   │   │
│   │   └── search/
│   │       ├── hybrid.py           # RRF fusion logic
│   │       ├── fts5.py             # FTS5 BM25 query builder
│   │       └── vector.py           # sqlite-vec KNN query + embedding (lazy load)
│   │
│   └── storage/
│       ├── db.py                   # aiosqlite connection pool + migration runner
│       ├── schema.sql              # DDL: documents, pipeline_jobs, entities, settings
│       ├── fts.sql                 # FTS5 virtual table DDL
│       ├── vec.sql                 # vec0 virtual table DDL
│       └── migrations/             # Numbered migration scripts
│
├── scripts/
│   └── build-sidecar.sh            # PyInstaller build → output to apps/desktop/src-tauri/binaries/
│
└── .planning/                      # GSD planning artifacts
    ├── PROJECT.md
    └── research/
```

### Structure Rationale

- **apps/desktop/**: All Tauri/SvelteKit code isolated. The frontend knows only HTTP + Tauri invoke, not Python internals.
- **backend/core/pipeline/**: Pipeline coordinator and job store are separate from stage workers — coordinator owns concurrency policy; workers own domain logic only.
- **backend/core/{extractors,classifiers,entity_extraction}/**: Each stage is independently testable. Base ABCs allow adding formats without touching coordinator.
- **backend/core/search/**: Hybrid search is a composed query, not a new storage concern. Lives in core, not storage.
- **backend/storage/**: All SQL DDL in one place. Migrations are numbered files. Storage module is the only code that touches SQLite directly.
- **scripts/build-sidecar.sh**: One-command PyInstaller build outputting to the exact path Tauri's externalBin expects.

---

## Architectural Patterns

### Pattern 1: Staged Idempotent Job Queue in SQLite

**What:** Documents enter a `pipeline_jobs` table with a `stage` column (SCAN → EXTRACT → OCR → CLASSIFY → ENTITY_EXTRACT → INDEX → DONE) and a `status` column (PENDING, IN_PROGRESS, DONE, FAILED, SKIPPED). Workers atomically advance `stage` on success or set `FAILED` with error detail on failure. On restart, any `IN_PROGRESS` rows are reset to `PENDING` for their current stage.

**When to use:** Always — this is the crash recovery mechanism. Without it, killed processes leave orphaned documents in unknown states.

**Trade-offs:** Adds a DB write per stage per document. At 10k docs with 5 stages = 50k rows max; completely fine for SQLite. Gain: full observability of pipeline state without external tooling.

**Schema sketch:**

```sql
CREATE TABLE pipeline_jobs (
  id          INTEGER PRIMARY KEY,
  file_path   TEXT NOT NULL UNIQUE,
  file_hash   TEXT,                        -- sha256; NULL until extracted
  stage       TEXT NOT NULL DEFAULT 'SCAN',
  status      TEXT NOT NULL DEFAULT 'PENDING',
  retry_count INTEGER NOT NULL DEFAULT 0,
  error_msg   TEXT,
  created_at  REAL NOT NULL DEFAULT (unixepoch('now', 'subsec')),
  updated_at  REAL NOT NULL DEFAULT (unixepoch('now', 'subsec'))
);

-- On startup crash recovery:
UPDATE pipeline_jobs SET status = 'PENDING'
WHERE status = 'IN_PROGRESS';
```

### Pattern 2: Python Sidecar via HTTP Localhost (not pure stdin/stdout)

**What:** The Python FastAPI server runs on a fixed localhost port (e.g. 8765). Tauri's Rust core spawns it as a sidecar via `shell().sidecar()` and polls `GET /health` until it responds (max ~5s startup). The SvelteKit frontend calls `fetch('http://localhost:8765/...')` directly. Rust uses stdin/stdout only for startup confirmation and clean shutdown signal.

**When to use:** Always for this architecture. Stdin/stdout is too limited for structured API calls. HTTP gives you full REST semantics, easy development (curl), and decouples frontend from Rust.

**Trade-offs:** Port conflict is the most common failure mode in production. Use a health-check retry loop at startup rather than a fixed sleep. Port should be configurable (stored in settings table + passed to sidecar via env var or CLI arg).

**Tauri config snippet:**
```json
// tauri.conf.json
{
  "bundle": {
    "externalBin": ["../../../backend/dist/pios-backend"]
  }
}
```

**Progress events:** Rust emits Tauri events (`app.emit("indexing-progress", payload)`) to the frontend when the Python backend posts progress updates to an internal SSE endpoint that Rust polls, or via a separate lightweight channel. For the thin slice: Python POSTs progress to Rust via a small `/notify` endpoint running on a Tauri-side HTTP receiver, or more simply, the frontend polls `GET /index/status` every 2 seconds.

### Pattern 3: asyncio Bounded Queue Pipeline with Semaphore-gated Workers

**What:** The pipeline coordinator runs as a background asyncio task. The watchdog observer runs in a thread and puts events into an `asyncio.Queue(maxsize=50)`. A worker pool (3-5 coroutines) consumes the queue, each protected by `asyncio.Semaphore(N)` to cap concurrent model-heavy stages. Stages that use ML models (OCR, embedding) get a narrower semaphore (1-2) than stages that don't (extract, classify = 3-4).

**When to use:** Always — this is the backpressure mechanism that prevents the pipeline from consuming unbounded memory when a large batch of files lands at once.

**Trade-offs:** Requires careful sentinel (None) propagation for clean shutdown. `asyncio.TaskGroup` (Python 3.11+) handles this cleanly. SQLite WAL mode required so multiple async reads don't block each other.

```python
# Coordinator skeleton
async def run_pipeline(db: aiosqlite.Connection):
    queue: asyncio.Queue = asyncio.Queue(maxsize=50)
    sem_heavy = asyncio.Semaphore(2)   # OCR, embedding
    sem_light = asyncio.Semaphore(4)   # extract, classify, entity

    async with asyncio.TaskGroup() as tg:
        tg.create_task(watcher_task(queue))       # produces
        for _ in range(4):
            tg.create_task(worker(queue, db, sem_heavy, sem_light))  # consumes
```

### Pattern 4: Hybrid Search via RRF at Query Time

**What:** At search time, run FTS5 BM25 query and sqlite-vec KNN query independently, then fuse results using Reciprocal Rank Fusion (RRF, k=60). Recency and classification scores are added as lightweight boosts on top of the RRF score, not as separate ranked lists.

**When to use:** Default search mode. Expose `mode=fts` and `mode=vector` as debug options.

**Trade-offs:** BM25 and cosine similarity operate on incompatible numeric scales — never average raw scores. RRF is scale-agnostic and typically outperforms weighted averaging. The embedding dimension matters: 384-dim MiniLM-L6-v2 is the sweet spot for memory vs quality; do not use 768-dim models idle.

```sql
-- Hybrid search: FTS5 + KNN, fused with RRF
WITH
  fts_results AS (
    SELECT rowid AS doc_id,
           rank AS bm25_rank,
           ROW_NUMBER() OVER (ORDER BY rank) AS fts_pos
    FROM fts_documents
    WHERE fts_documents MATCH :query
    LIMIT 50
  ),
  vec_results AS (
    SELECT doc_id,
           distance,
           ROW_NUMBER() OVER (ORDER BY distance) AS vec_pos
    FROM vec_doc_embeddings
    WHERE embedding MATCH :query_vec
      AND k = 50
  )
SELECT
  COALESCE(f.doc_id, v.doc_id) AS doc_id,
  (COALESCE(1.0/(60 + f.fts_pos), 0) +
   COALESCE(1.0/(60 + v.vec_pos), 0)) AS rrf_score
FROM fts_results f
FULL OUTER JOIN vec_results v ON f.doc_id = v.doc_id
ORDER BY rrf_score DESC
LIMIT :limit;
```

Recency boost: multiply `rrf_score` by `(1 + 0.1 * recency_factor)` where `recency_factor` decays from 1.0 (today) to 0.0 (>2 years). Classification score: if query matches classification label, add a fixed 0.05 bonus. Keep these boosts small — they should nudge, not dominate.

### Pattern 5: Lazy Model Loading with Idle Unload

**What:** Embedding model and any LLM-based classifier/extractor are loaded on first use, held in a module-level singleton. An idle timer (30 minutes of no indexing/search) triggers `del _model; gc.collect()` to release memory. The model reloads on next request, adding ~2-3 seconds latency.

**When to use:** Always — this is what keeps idle memory under 300MB. The embedding model (MiniLM-L6-v2 in FP16) is ~170MB loaded; without lazy loading, it would be resident from startup.

**Trade-offs:** Cold-start latency on first search after idle (~2-3 seconds for model load). Acceptable for a personal desktop tool. Signal the frontend with a loading state.

```python
_embedding_model = None
_last_used = 0.0

def get_embedding_model():
    global _embedding_model, _last_used
    if _embedding_model is None:
        _embedding_model = SentenceTransformer(
            "all-MiniLM-L6-v2",
            device="cpu"
        )
        # Half precision to cut memory from ~90MB to ~45MB
        _embedding_model.half()
    _last_used = time.time()
    return _embedding_model

async def idle_unload_loop():
    """Unload model after 30 minutes of inactivity."""
    global _embedding_model
    while True:
        await asyncio.sleep(300)
        if _embedding_model and time.time() - _last_used > 1800:
            del _embedding_model
            _embedding_model = None
            gc.collect()
```

---

## Data Flow

### Document Ingestion Flow

```
[File system event: created/modified]
    │
    ↓
Watchdog Observer (thread)
    │  debounce 1s, coalesce bursts
    ↓
asyncio.Queue (bounded, maxsize=50) ← backpressure point
    │
    ↓
Pipeline Coordinator picks up job
    │  INSERT INTO pipeline_jobs (path, stage='SCAN', status='PENDING')
    │  or UPDATE stage back to earliest changed stage on modify
    ↓
Stage: EXTRACT
    │  MarkItDown → text; if empty → PyMuPDF; if still empty → flag for OCR
    │  UPDATE pipeline_jobs SET stage='OCR'|'CLASSIFY', status='DONE'
    ↓
Stage: OCR (conditional — only if EXTRACT yielded no text)
    │  EasyOCR on page images; write text to documents.ocr_text
    │  UPDATE pipeline_jobs SET stage='CLASSIFY', status='DONE'
    ↓
Stage: CLASSIFY
    │  Keyword-based rule match against doc type taxonomy
    │  UPDATE documents SET doc_type='invoice'
    │  UPDATE pipeline_jobs SET stage='ENTITY_EXTRACT', status='DONE'
    ↓
Stage: ENTITY_EXTRACT
    │  Regex patterns for dates, amounts, PAN, policy numbers
    │  INSERT INTO entities (doc_id, type, value, confidence)
    │  UPDATE pipeline_jobs SET stage='INDEX', status='DONE'
    ↓
Stage: INDEX
    │  INSERT INTO fts_documents (FTS5 content)
    │  Embed text → float[384] → INSERT INTO vec_doc_embeddings
    │  UPDATE pipeline_jobs SET stage='DONE', status='DONE'
    ↓
Emit progress event → FastAPI SSE → Rust → Tauri event → SvelteKit store update
```

### Search Flow

```
[User types query in SearchBar]
    │
    ↓ (debounce 300ms)
SvelteKit store triggers fetch('http://localhost:8765/search?q=...')
    │
    ↓
FastAPI GET /search
    │  1. Embed query → float[384] (lazy model load if cold)
    │  2. FTS5 BM25 query → ranked list (top 50)
    │  3. sqlite-vec KNN query → ranked list (top 50)
    │  4. RRF fusion → merged ranked list
    │  5. Apply recency + classification boosts
    │  6. JOIN documents for title/path/snippet
    │
    ↓
JSON response → SvelteKit → render results
```

### File Deletion Flow

```
[File deleted from watched folder]
    │
    ↓
Watchdog on_deleted event
    │
    ↓
Pipeline Coordinator
    │  UPDATE documents SET deleted_at = now() WHERE path = :path
    │  DELETE FROM fts_documents WHERE rowid = :doc_id
    │  DELETE FROM vec_doc_embeddings WHERE doc_id = :doc_id
    │  DELETE FROM entities WHERE doc_id = :doc_id
    │  UPDATE pipeline_jobs SET status='DELETED'
    │
    ↓ (soft delete — document record retained for audit)
```

---

## Component Build Order (Thin Vertical Slice)

The vertical slice MUST be built in dependency order. Each level depends on the one above it being stable.

```
Level 1 — Storage foundation (no dependencies)
  • schema.sql: documents, pipeline_jobs tables
  • storage/db.py: aiosqlite connection, WAL mode pragma
  • schema migration runner

Level 2 — Extraction (depends on Level 1)
  • extractors/markitdown.py: text extraction
  • extractors/pymupdf.py: PDF fallback
  • Manual test: extract a PDF, write text to DB

Level 3 — Pipeline coordinator (depends on Levels 1-2)
  • watcher.py: watchdog observer + debounce
  • coordinator.py: asyncio queue + worker dispatch
  • job_store.py: CRUD for pipeline_jobs
  • Test: drop a file → see it in pipeline_jobs as DONE

Level 4 — Classification + entity extraction (depends on Level 3)
  • classifiers/keyword_classifier.py: regex/keyword rules
  • entity_extraction/regex_extractor.py: dates, amounts, PAN
  • Test: classify an invoice, extract date + amount

Level 5 — Search (depends on Level 1 + a few indexed docs)
  • fts.sql: FTS5 virtual table
  • vec.sql: vec0 virtual table (sqlite-vec extension)
  • storage schema updated with embedding dimension
  • search/fts5.py: BM25 keyword query
  • search/vector.py: KNN query + lazy embedding model load
  • search/hybrid.py: RRF fusion
  • Test: search returns results with correct ranking

Level 6 — FastAPI layer (depends on Levels 1-5)
  • api/routes/: documents, search, index, health
  • main.py: startup sequence, pipeline coordinator launch

Level 7 — Tauri shell (depends on Level 6)
  • Tauri sidecar config, spawn/kill logic, health poll
  • SvelteKit routes: browse, search bar, progress indicator
  • End-to-end test: drop file → watch it index → search → find it
```

---

## Scaling Considerations

This is a single-user personal desktop tool. "Scaling" means: 10k+ documents on one machine.

| Concern | At 1k docs | At 10k docs | At 100k docs |
|---------|------------|-------------|--------------|
| FTS5 query | <1ms | <10ms | <100ms (acceptable) |
| Vector KNN (sqlite-vec) | <5ms | <20ms | <200ms — consider ANN index |
| Pipeline throughput | Fine, no throttle | Need semaphore limiting | Need batch embedding |
| Memory (idle) | ~80MB (no models) | ~80MB | ~80MB |
| Memory (indexing) | ~200MB (model loaded) | ~200MB | ~200MB |
| Storage | ~50MB | ~500MB (w/ embeddings) | ~5GB |
| Embedding storage (float32 384-dim) | 1.5MB | 15MB | 150MB |

### Scaling Priorities

1. **First bottleneck:** Embedding generation speed — 50ms/doc × 10k docs = 8 minutes. Mitigate with batch encoding (`model.encode(texts, batch_size=32)`) and only re-embedding on content change (file hash check).
2. **Second bottleneck:** sqlite-vec KNN scan at 100k docs. Mitigation: `vec0` supports partitioned search and `LIMIT` + metadata pre-filter. Do FTS5 first (fast), then vector-re-rank top-N, not full KNN.
3. **Third bottleneck:** SQLite write contention during bulk ingest. One writer at a time is fine with WAL; pipeline coordinator serializes writes via the job queue naturally.

---

## Anti-Patterns

### Anti-Pattern 1: Running Embedding Model at Startup

**What people do:** Load `SentenceTransformer` in `main.py` startup to avoid cold-start latency on first search.

**Why it's wrong:** MiniLM-L6-v2 loads ~90-170MB (FP32/FP16). Combined with FastAPI, SQLite connections, and Tauri/WebView overhead, idle memory easily exceeds 300MB. Most users open the app, do not search, and leave it running in the tray.

**Do this instead:** Lazy load on first search request. Signal the UI with a "loading..." state. The ~2-3 second cold start is acceptable; permanent memory bloat is not.

### Anti-Pattern 2: Averaging BM25 and Cosine Scores Directly

**What people do:** `final_score = 0.5 * bm25_score + 0.5 * cosine_sim`

**Why it's wrong:** BM25 produces scores in the 0–25 range; cosine similarity produces 0–1. Averaging makes BM25 completely dominate. Results look like pure keyword search with occasional semantic accidents.

**Do this instead:** RRF. Use rankings, not raw scores. `rrf = 1/(60+rank_fts) + 1/(60+rank_vec)`.

### Anti-Pattern 3: Processing Files Synchronously in the Watchdog Handler

**What people do:** Call `extract_text(path)` directly inside `on_created()` or `on_modified()`.

**Why it's wrong:** Watchdog handlers run in the observer thread. A slow extraction (multi-page PDF) blocks the observer, causing missed events for other files. On macOS, the OS-level FSEvent buffer can overflow during large folder moves, causing permanent event loss.

**Do this instead:** Watchdog handler only enqueues the path into the asyncio queue. All processing happens in worker coroutines, not the observer thread.

### Anti-Pattern 4: Separate Vector Database Process

**What people do:** Run Chroma, Qdrant, or Weaviate as a separate service.

**Why it's wrong:** For a personal desktop tool with <100k docs, a separate vector DB adds ~150-500MB of additional memory (the service itself), introduces a startup dependency, and requires IPC to a second process. sqlite-vec integrates directly into SQLite — same connection, same transaction, zero overhead.

**Do this instead:** sqlite-vec in the same SQLite file via the extension. If KNN performance degrades at >50k docs, benchmark first before switching.

### Anti-Pattern 5: Storing Full Document Text in the FTS5 Content Table

**What people do:** Create a `fts_documents` table that holds all document text directly.

**Why it's wrong:** Text is duplicated (once in `documents.extracted_text`, once in FTS5's internal storage). For 10k PDFs this wastes significant disk.

**Do this instead:** Use FTS5 external content tables (`content='documents' content_rowid='id'`). FTS5 stores only the inverted index; text lives in the main table once.

### Anti-Pattern 6: Polling Tauri Events for Real-Time Progress

**What people do:** Use `window.__TAURI__.event.listen()` to receive hundreds of per-document progress events from Rust.

**Why it's wrong:** Tauri's event system is not designed for high-throughput. Per the official docs: "The event system was not designed for low latency or high throughput situations."

**Do this instead:** Frontend polls `GET /index/status` every 2-3 seconds for bulk progress (total/done/failed counts). Reserve Tauri events for coarse-grained state changes (indexing started, indexing paused, indexing complete). For future streaming needs, use Tauri Channels API.

---

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| EasyOCR | Python subprocess or direct import; lazy load | ~300MB model; load only for scanned docs, not at startup |
| MarkItDown | Direct Python import; synchronous | Handles PDF/DOCX/XLSX natively; no OCR for scanned PDFs |
| PyMuPDF (fitz) | Direct import; synchronous | Fast PDF text extraction fallback; smaller footprint than pdfplumber |
| sentence-transformers | Lazy singleton; CPU device | MiniLM-L6-v2 FP16 target; ~45MB loaded |
| sqlite-vec | SQLite extension loaded via `conn.load_extension()` | Must build platform binary; included in pypi wheel since 0.1.x |
| Groq API | HTTP client; strictly opt-in | For LLM classification/extraction in later milestones; never called without user consent |
| Ollama | HTTP client to localhost:11434; strictly opt-in | Local LLM for AI Q&A in later milestone; not needed for Milestone 1 |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| SvelteKit WebView ↔ Tauri Rust | `invoke()` for commands; `listen()` for events; Channels for streaming | Keep Rust commands thin — they should delegate to Python, not implement business logic |
| Tauri Rust ↔ Python sidecar | stdin/stdout for lifecycle (start/stop); HTTP REST for all data | Rust must handle Python startup failure gracefully — show error dialog, not silent hang |
| FastAPI routes ↔ Pipeline Coordinator | Direct Python function calls (same process) | No queue between them; routes call `coordinator.enqueue(path)` synchronously |
| Pipeline Coordinator ↔ Stage Workers | asyncio.Queue + Semaphore | Workers are coroutines in the same event loop; not separate threads or processes |
| Stage Workers ↔ SQLite | aiosqlite (async) | All writes serialized by SQLite WAL writer lock; use WAL mode pragma on first connection |
| sqlite-vec ↔ SQLite | Same connection via `load_extension()` | Vector queries and FTS5 queries can join in the same SQL statement |

---

## Sources

- Tauri v2 sidecar documentation: https://v2.tauri.app/develop/sidecar/ (MEDIUM confidence — official docs)
- Tauri v2 calling frontend: https://v2.tauri.app/develop/calling-frontend/ (MEDIUM confidence — official docs)
- tauri-svelte-python template: https://github.com/PrabhuKiran8790/tauri-svelte-python (LOW confidence — community implementation)
- Tauri + FastAPI sidecar production guide: https://aiechoes.substack.com/p/building-production-ready-desktop (LOW confidence — practitioner blog)
- sqlite-vec hybrid search (author's blog): https://alexgarcia.xyz/blog/2024/sqlite-vec-hybrid-search/index.html (MEDIUM confidence — library author)
- RRF hybrid search architecture: https://ceaksan.com/en/hybrid-search-fts5-vector-rrf (LOW confidence — community blog, cross-checked with sqlite-vec author)
- Python asyncio backpressure: https://www.kherashanu.com/blogs/2020-asyncio-at-scale-backpressure-structured-concurrency-cancellation (LOW confidence)
- MarkItDown GitHub: https://github.com/microsoft/markitdown (MEDIUM confidence — official repo)
- watchdog documentation: https://python-watchdog.readthedocs.io/en/stable/api.html (MEDIUM confidence — official docs)
- Sentence Transformers efficiency: https://sbert.net/docs/sentence_transformer/usage/efficiency.html (MEDIUM confidence — official docs)
- persist-queue PyPI: https://pypi.org/project/persist-queue/ (MEDIUM confidence — library docs)

---

*Architecture research for: PIOS — local-first desktop document intelligence (Milestone 1: Document Vault + Search)*
*Researched: 2026-06-24*
