# Project Research Summary

**Project:** PIOS — Personal Intelligence OS (Milestone 1: Document Vault + Search)
**Domain:** Local-first desktop document indexing + hybrid search
**Researched:** 2026-06-24
**Confidence:** MEDIUM

## Executive Summary

PIOS Milestone 1 is a local-first desktop document vault with continuous indexing, OCR, classification, entity extraction, and hybrid (keyword + semantic) search. The domain is well-understood — DEVONthink, Paperless-ngx, and Recoll are established reference points — but PIOS differentiates by delivering true local hybrid search (no competitor ships it), structured entity extraction visible in the UI, and a classification taxonomy tuned for personal/Indian documents, all within a Tauri v2 desktop shell with a hard idle-memory ceiling of 300MB. The research validates the proposed stack with one concrete change: replace Tesseract with `rapidocr-onnxruntime` as the local OCR engine to avoid OS binary dependencies and PyInstaller packaging complexity.

The recommended architecture is a FastAPI HTTP sidecar (Python, bundled via PyInstaller) communicating with the Tauri/SvelteKit frontend over localhost:8765, with all state in SQLite using WAL mode, FTS5 for keyword search, and sqlite-vec for vector storage. Embeddings use fastembed + BAAI/bge-small-en-v1.5 (384-dim, ONNX, CPU-only), lazy-loaded on demand and unloaded after 30 minutes of idle to stay within the memory budget. Hybrid search uses Reciprocal Rank Fusion (k=60) from day one — weighted score averaging is explicitly an anti-pattern given incompatible BM25/cosine score scales. A staged idempotent job queue in `pipeline_jobs` (stage-per-row) provides crash recovery across all pipeline stages.

The top risks are: (1) cloud-sync placeholder files (Dropbox SmartSync, OneDrive Files On Demand) silently failing or triggering downloads at indexing time — must be mitigated in the watcher before any extraction work begins; (2) inotify watch limit exhaustion on Linux with large document trees; (3) PyInstaller + Tauri sidecar packaging failures that only surface at distribution time — the packaged binary must be tested in week one, not deferred to the end of the milestone. Every other pitfall (memory budget, RRF, SQLite concurrency, content-hash dedup) follows directly from architectural decisions made up front.

---

## Key Findings

### Recommended Stack

The proposed Tauri v2 + SvelteKit + Python sidecar stack is validated and well-suited to the problem. No major substitutions are warranted. The key clarifications are: use fastembed (ONNX) instead of Ollama for M1 embeddings (Ollama's idle memory alone exhausts the 300MB budget); use `rapidocr-onnxruntime` instead of Tesseract for local OCR (avoids OS binary install and PyInstaller bundling complexity); use `pysqlite3` on macOS to get SQLite extension loading (system SQLite on macOS disables it); pin `onnxruntime` to one version shared by fastembed and rapidocr to prevent DLL conflicts in the PyInstaller bundle.

**Core technologies:**
- **Tauri v2.9.6**: Desktop shell — ~3MB bundle vs Electron's ~96MB; native window, tray, sidecar lifecycle
- **SvelteKit 2.20.4 + adapter-static**: Frontend UI — SSR disabled, compiles to static HTML/JS/CSS for Tauri webview
- **Python 3.12**: Background worker runtime — FastAPI sidecar, pipeline, extraction, search
- **FastAPI 0.115+**: HTTP API server — REST + SSE over localhost:8765; the established Tauri+Python IPC pattern
- **PyInstaller 6.x**: Bundle Python into a single sidecar binary registered in Tauri `externalBin`
- **SQLite 3.45+ via pysqlite3**: Primary storage for documents, metadata, entities, FTS5 index, job queue, settings
- **sqlite-vec 0.1.9**: Vector KNN search embedded in SQLite — brute-force SIMD, safe for 10k docs at 384 dims
- **fastembed + BAAI/bge-small-en-v1.5**: Local ONNX embeddings — 384-dim, ~240MB peak RAM during batch, ~0MB idle (lazy-loaded, idle-unloaded)
- **rapidocr-onnxruntime 1.4.4**: Local OCR — PaddleOCR models via ONNX, ~80MB, ~0.2s/page, no OS binary
- **watchdog 6.0.0**: Filesystem events — FSEvents (macOS) / inotify (Linux) / ReadDirectoryChangesW (Windows)
- **markitdown 0.1.4**: Primary text extraction for DOCX/PPTX/XLSX/HTML/CSV — pin exact version (0.x API-unstable)
- **PyMuPDF 1.27.x**: PDF primary extractor (structure-aware, 10-50x faster than alternatives); MarkItDown is for Office docs only
- **spaCy en_core_web_sm**: NER baseline for names, dates, orgs (~12MB, fast CPU inference)

**OCR conflict resolved:** STACK.md recommends `rapidocr-onnxruntime` (~80MB, pure ONNX, no OS binary); ARCHITECTURE.md referenced EasyOCR (~300MB) / Tesseract. **RapidOCR wins.** It satisfies the <300MB idle constraint and eliminates OS binary install complexity. A memory-benchmark spike should validate peak RAM during a batch OCR run before declaring OCR done.

### Expected Features

**Must have (table stakes) — P1 for Milestone 1:**
- Folder watch: continuous incremental re-index with FSEvents/inotify, deleted-file cleanup
- Text extraction: PyMuPDF primary for PDFs; MarkItDown for Office docs; python-docx/openpyxl fallbacks
- OCR: RapidOCR ONNX for image/scanned pages; per-document confidence badge
- Exact dedup: SHA-256 content hash at ingest; suppress duplicate in search; "show duplicates" toggle
- Document classification: ~15-type personal taxonomy; heuristic + zero-shot; confidence indicator; user override
- Entity extraction: names, dates, amounts, expiry dates, reference numbers displayed in document detail pane
- FTS5 keyword search: BM25 ranking, snippet highlighting, sub-2-second at 10k+ docs
- Semantic search: local embeddings via fastembed + bge-small-en-v1.5; sqlite-vec store
- Hybrid search: FTS5 pre-filter → vector re-rank → RRF (k=60) combining BM25 + cosine + recency + classification boost
- Metadata filters: date range, document type, file type
- Document list + grid browse views (sortable columns; thumbnail previews)
- Folder tree sidebar navigation
- Document detail / preview pane: embedded PDF, image view, text view with highlights, entity sidebar
- Dashboard: recent 20 docs, total indexed, pending OCR, low-confidence count
- Indexing progress: non-blocking progress indicator; search usable during indexing
- Saved searches (basic): save current query + filters as named collection; re-execute on open

**Should have (competitive differentiators) — P2 after core is stable:**
- Near-duplicate detection (SimHash over extracted text) — no competitor ships this
- Keyboard-first navigation (j/k, `/` to search, Enter to open)
- OCR retry queue (manual "re-OCR this document")
- Bulk edit (assign classification to multiple selected docs)

**Defer to later milestones (explicitly out of scope for M1):**
- AI Q&A / RAG chat with citations — Milestone 2
- Timeline engine (financial / identity / property) — Milestone 4
- Finance intelligence (CAS, Demat, MF statements, India-specific) — Milestone 5
- Task automation (expiry reminders, Kanban) — Milestone 6
- Plugin framework — Milestone 8
- Ollama local LLM — not started in M1 (violates idle RAM budget)

### Architecture Approach

The system is a three-layer architecture: (1) Tauri v2 desktop shell hosting a SvelteKit webview for all UI, (2) a Python FastAPI sidecar running on localhost:8765 that owns all document processing and search logic, and (3) SQLite as the single storage layer for documents, metadata, FTS5 index, vector embeddings (via sqlite-vec), entities, job state, and settings. The frontend communicates exclusively via HTTP fetch to the FastAPI sidecar; Tauri Rust is thin (spawn/kill sidecar, native permissions, tray, health-poll). The pipeline uses a staged idempotent job queue in SQLite (`pipeline_jobs` table, stage-per-row) for crash recovery, an asyncio bounded queue with semaphore-gated workers for backpressure, and SQLite WAL mode with a single-writer-queue pattern to prevent SQLITE_BUSY errors. Frontend polls `GET /index/status` every 2-3 seconds for progress; Tauri event system is reserved for coarse-grained state changes only.

**Major components:**
1. **SvelteKit WebView** — all UI: browse, search, dashboard, settings; HTTP client to :8765; Svelte stores for reactive state
2. **Tauri Rust Core** — sidecar lifecycle (spawn/kill/health-poll); native OS permissions; window + tray; stdin/stdout lifecycle only
3. **FastAPI Layer** — REST endpoints: `GET /search`, `GET /docs`, `POST /index/scan`, `GET /index/status`, `GET /health`
4. **Pipeline Coordinator** — asyncio bounded queue (maxsize=50); semaphore-gated workers (heavy=2 for OCR/embedding, light=4 for extract/classify)
5. **Watcher (watchdog)** — FSEvents/inotify; debounce 1s; enqueues into asyncio queue (does NOT process inline)
6. **Stage Workers** — Extract → OCR (conditional) → Classify → Entity Extract → Index; each advances `pipeline_jobs.stage` atomically
7. **Search (hybrid.py)** — FTS5 BM25 + sqlite-vec KNN → RRF fusion → recency + classification boosts
8. **Storage Layer** — SQLite WAL; FTS5 external content table; sqlite-vec vec0 virtual table; aiosqlite

**Pipeline stage order:** `SCAN → EXTRACT → OCR (if image) → CLASSIFY → ENTITY_EXTRACT → INDEX (FTS5 + embed + vec)`

### Critical Pitfalls

1. **Cloud-sync placeholder files (Dropbox SmartSync / OneDrive Files On Demand)** — Check file size > 0 and offline attribute flags before opening any file; retry with backoff. Must be in the watcher from the start.

2. **PyInstaller + Tauri sidecar packaging failures** — Build and test packaged binary on a clean machine in week 1. Sidecar binary name must include exact platform triple; shutdown via stdin signal (not `process.kill()`); macOS requires individual codesign `--options runtime`.

3. **Embedding model blowing the 300MB idle budget** — fastembed lazy-loads on first use and must be explicitly unloaded after 30 minutes of idle with `gc.collect()`. FastAPI process at idle with no model = ~50-80MB; model load peaks at ~240MB. Validate with memory profiler before merging.

4. **SQLite SQLITE_BUSY from concurrent workers** — Single-writer-queue pattern: workers extract in memory, a single writer coroutine commits results. Never hold the write lock during OCR or embedding generation.

5. **inotify watch limit exhaustion on Linux** — Default limit is 8,192 watches/user. Set `fs.inotify.max_user_watches = 524288`, surface user-visible warning if OSError caught at startup, exclude `.git`/`node_modules`/`__pycache__`.

6. **Re-OCR churn from mtime-only change detection** — Always compare SHA-256 content hash (first + last 64KB) before re-queuing a file. Cloud sync clients touch mtime on metadata updates without content changes.

7. **Hybrid search weighted-average fusion** — BM25 is unbounded; cosine is [0,1]. Use RRF (k=60) from day one. Never implement weighted average even as an interim.

---

## Implications for Roadmap

Based on the combined research, the build order is strictly dependency-driven. Storage before extraction, extraction before search, sidecar API before UI. Packaging must be validated before feature work is complete.

### Phase 1: Infrastructure + Storage Foundation
**Rationale:** Everything else depends on storage schema, SQLite WAL setup, the pipeline job queue, and a working packaged sidecar binary. Packaging must be proven early — failures only surface at build time. DB backup + integrity check belongs here.
**Delivers:** SQLite schema (documents, pipeline_jobs, entities, settings), aiosqlite + WAL + pysqlite3, schema migration runner, FastAPI skeleton with /health, PyInstaller build script with correct platform-triple naming, Tauri sidecar spawn/kill/health-poll, DB backup on shutdown + startup integrity check.
**Avoids:** Pitfall 9 (packaging failures), Pitfall 12 (DB corruption without recovery)

### Phase 2: Filesystem Watcher + Ingestion Pipeline
**Rationale:** The watcher + pipeline coordinator is the backbone that feeds all downstream features. Cloud-sync placeholder detection, content hash dedup, and move detection must be designed in here — not added as patches.
**Delivers:** watchdog observer with debounce + asyncio queue; pipeline coordinator with semaphore-gated workers; pipeline_jobs stage advancement; SHA-256 content hash at ingest; cloud-sync placeholder detection; inotify limit check + warning on Linux; soft-delete on file removal.
**Avoids:** Pitfall 1 (placeholder files), Pitfall 2 (inotify limit), Pitfall 3 (SQLite concurrency), Pitfall 4 (re-OCR churn), Pitfall 11 (move as delete+create)
**Features:** Folder watch (P1), deleted-file cleanup (P1), exact dedup SHA-256 (P1), indexing progress (P1)

### Phase 3: Text Extraction + OCR
**Rationale:** Text is the input to every downstream feature. OCR is the hardest extraction path and must be proven before classification or search are built on top of it.
**Delivers:** PyMuPDF primary PDF extractor; MarkItDown for Office docs; python-docx/openpyxl fallbacks; RapidOCR ONNX for image pages with scanned-vs-digital heuristic (printable char ratio); per-document OCR confidence badge; privacy-safe temp file handling.
**Memory spike needed:** Validate peak RAM during batch OCR with RapidOCR on realistic Indian documents before merging.
**Avoids:** Pitfall 5 (OCR on digital PDFs / skip on scanned), Pitfall 10 (privacy leaks via /tmp)
**Features:** Text extraction (P1), OCR (P1), OCR confidence badge (P2)

### Phase 4: Classification + Entity Extraction
**Rationale:** Classification and entity extraction run on extracted text and feed search ranking and the document detail pane. Both are lower-priority background steps that must not block time-to-first-searchable.
**Delivers:** Keyword/rule-based classifier for ~15-type personal taxonomy; zero-shot via fastembed cosine similarity as upgrade path; regex entity extractor (dates, amounts, PAN format, policy/account numbers); spaCy en_core_web_sm for name NER; entities in document detail pane; user override (one-click classification correction).
**Features:** Document classification (P1), entity extraction display (P1), confidence indicator + user correction (P1)

### Phase 5: Search — FTS5 + Vector + Hybrid
**Rationale:** Search is the core value proposition. FTS5 is built into SQLite. Vector search requires fastembed + sqlite-vec with lazy loading and idle unload. Hybrid search uses RRF from the start. Benchmark sqlite-vec KNN at 10k synthetic docs before declaring done.
**Delivers:** FTS5 external content virtual table; BM25 keyword search with snippet() highlighting; fastembed lazy model load + 30-minute idle unload; sqlite-vec vec0 vector index (384-dim float); RRF hybrid fusion (k=60) with recency decay + classification boost; metadata filters; GET /search endpoint; sub-2-second validated at 10k docs.
**Avoids:** Pitfall 6 (embedding model memory), Pitfall 7 (high-dim embeddings), Pitfall 8 (weighted average fusion)
**Features:** FTS5 search (P1), semantic search (P1), hybrid search (P1), metadata filters (P1)

### Phase 6: Frontend UI — Browse + Search + Dashboard
**Rationale:** Frontend can only be built once the API is stable. SvelteKit adapter-static with SSR disabled is the established Tauri pattern.
**Delivers:** SvelteKit routes: browse (list + grid), search bar (300ms debounce), document detail/preview pane (pdf.js, image viewer, text view, entity sidebar), folder tree sidebar, dashboard (recent 20 docs, stats, indexing progress via 2s polling), saved searches (basic).
**Features:** List + grid browse (P1), folder tree (P1), document detail/preview (P1), dashboard (P1), progress indicator (P1), saved searches (P2)

### Phase 7: End-to-End Validation + Privacy Audit
**Rationale:** The "looks done but isn't" checklist from PITFALLS.md must be executed as a dedicated phase, not an afterthought.
**Delivers:** Packaging test on clean macOS machine; memory profile at idle (<300MB); SQLITE_BUSY stress test; cloud OCR consent gate verified; /tmp inspection after worker kill; DB corruption → restore path tested; inotify limit verified on Linux.
**Avoids:** All remaining pitfall verification items

### Phase Ordering Rationale

- Storage before everything — no worker runs without DB connection and schema
- Packaging in Phase 1 — PyInstaller + Tauri build failures discovered at the end of a milestone is unacceptable risk
- Watcher before extraction — pipeline coordinator defines the concurrency model that extraction workers must fit into
- Extraction before classification/entity — downstream stages operate on extracted text, not raw bytes
- Classification/entity before search — required for hybrid ranking boosts and filter facets
- Search before frontend — API contract must be real before UI is built against it
- End-to-end validation as its own phase — privacy, memory, and packaging checks deserve dedicated time

### Research Flags

Phases needing deeper research during planning:
- **Phase 3 (OCR):** RapidOCR memory and accuracy on realistic Indian documents (PAN card, CAS statement, bank statement — multi-page, Hindi+English mix) is unvalidated. The ~80MB / ~0.2s/page spec is from PyPI docs. Spike before committing the pipeline.
- **Phase 5 (Vector Search):** sqlite-vec brute-force KNN at 10k × 384-dim is estimated safe (<20ms) but not benchmarked on target hardware. Run synthetic benchmark early.
- **Phase 6 (Frontend):** pdf.js in Tauri WebKit (macOS) has known rendering edge cases for complex PDFs. Spike to confirm embedded preview is viable or whether OS Quick Look fallback is needed.

Phases with standard patterns (skip research-phase):
- **Phase 1 (Infrastructure):** SQLite WAL, aiosqlite, PyInstaller + Tauri externalBin — all well-documented with real-world templates
- **Phase 2 (Watcher):** watchdog is mature; cloud-sync placeholder detection pattern is documented in platform SDKs
- **Phase 4 (Classification):** Keyword/rule-based classification is trivial; spaCy NER and zero-shot via fastembed are well-documented

---

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM | All core library choices cross-validated. RapidOCR memory figures are from PyPI docs, not PIOS-specific benchmarks. onnxruntime version alignment (fastembed + rapidocr) needs a requirements.txt integration test. |
| Features | MEDIUM | Derived from comparison with DEVONthink, Paperless-ngx, Recoll. Differentiators (hybrid search, entity extraction, India-specific taxonomy) have no external benchmark — proven in use. |
| Architecture | MEDIUM | IPC pattern verified against real Tauri v2 + Python templates. Pipeline patterns are standard. Memory estimates are library-level benchmarks, not end-to-end PIOS profiling. |
| Pitfalls | MEDIUM | Cross-checked across multiple sources. Cloud-sync placeholder behaviour and inotify limits verified against documentation and community reports. sqlite-vec limits confirmed by library author. |

**Overall confidence:** MEDIUM

### Gaps to Address

- **RapidOCR on Indian documents:** Spike with realistic documents (PAN card, CAS statement, bank statement) early in Phase 3. If RapidOCR underperforms, cloud vision fallback path becomes more important.
- **onnxruntime version pinning:** fastembed and rapidocr-onnxruntime share onnxruntime. Lock the exact compatible version triplet in requirements.txt and validate in the PyInstaller bundle during Phase 1.
- **macOS pysqlite3 in PyInstaller bundle:** The pysqlite3-binary workaround for macOS SQLite extension loading may have edge cases in a PyInstaller bundle. Validate in Phase 1.
- **pdf.js in Tauri WebKit:** Complex PDF rendering in WebKit may have gaps. Design a fallback to OS Quick Look into Phase 6 from the start.
- **inotify on CI:** Phase 2 tests with large directory trees will fail on standard Linux CI with default inotify limits. CI setup must include the sysctl configuration.

---

## Sources

### Primary (MEDIUM confidence — official documentation)
- [Tauri v2 sidecar docs](https://v2.tauri.app/develop/sidecar/) — IPC mechanism, externalBin config
- [Tauri v2 SvelteKit guide](https://v2.tauri.app/start/frontend/sveltekit/) — adapter-static, SSR disabled
- [sqlite-vec Python docs](https://alexgarcia.xyz/sqlite-vec/python.html) — capabilities, macOS extension loading gotcha
- [fastembed GitHub (qdrant/fastembed)](https://github.com/qdrant/fastembed) — ONNX, lazy loading, bge-small-en-v1.5
- [markitdown GitHub (microsoft/markitdown)](https://github.com/microsoft/markitdown) — v0.1.4, format coverage, 0.x instability
- [watchdog docs](https://python-watchdog.readthedocs.io/en/stable/api.html) — FSEvents/inotify/ReadDirectoryChangesW

### Secondary (MEDIUM confidence — library authors and practitioners)
- [sqlite-vec hybrid search blog (Alex Garcia)](https://alexgarcia.xyz/blog/2024/sqlite-vec-hybrid-search/index.html) — RRF, FTS5 + vec0 SQL
- [rapidocr-onnxruntime PyPI](https://pypi.org/project/rapidocr-onnxruntime/) — v1.4.4, ~80MB, ~0.2s/page
- [example-tauri-v2-python-server-sidecar (dieharders)](https://github.com/dieharders/example-tauri-v2-python-server-sidecar) — HTTP sidecar pattern
- [Tauri GitHub issue #11992](https://github.com/tauri-apps/tauri/issues/11992) — macOS notarization + sidecar signing
- [PyMuPDF PyPI](https://pypi.org/project/PyMuPDF/) — v1.27.2.3
- [DEVONthink 4](https://www.devontechnologies.com/apps/devonthink/new) — competitor feature reference
- [Paperless-ngx docs](https://docs.paperless-ngx.com/usage/) — competitor feature reference

### Tertiary (LOW confidence — practitioner blogs, needs validation)
- [FastAPI + Tauri production guide (aiechoes.substack.com)](https://aiechoes.substack.com/p/building-production-ready-desktop) — PyInstaller bundling
- [Best OCR Python 2026 (codesota.com)](https://www.codesota.com/ocr/best-for-python) — comparative OCR analysis
- [RRF hybrid search analysis (ceaksan.com)](https://ceaksan.com/en/hybrid-search-fts5-vector-rrf) — RRF vs weighted average

---
*Research completed: 2026-06-24*
*Ready for roadmap: yes*
