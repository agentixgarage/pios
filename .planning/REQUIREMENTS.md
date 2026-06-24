# Requirements: PIOS — Document Vault + Search (Milestone 1)

**Defined:** 2026-06-24
**Core Value:** The user can find-and-ask over their own documents, locally, with answers that link back to the source document. (Milestone 1 delivers the find half; ask/Q&A is Milestone 2.)

> Scope: this is the **thin vertical slice** — folder ingestion, indexing, extraction, OCR, classification, entity extraction, and keyword/semantic/hybrid search with a desktop browse UI. AI Q&A, timeline, finance, and tasks are later milestones (see Out of Scope).

## v1 Requirements

Requirements for the Milestone 1 release. Each maps to a roadmap phase (see Traceability).

### Platform & Foundation

- [ ] **PLT-01**: Tauri v2 + SvelteKit desktop shell drives a Python FastAPI sidecar over localhost (spawn / health-poll / graceful shutdown)
- [ ] **PLT-02**: All state in SQLite (WAL mode, FTS5, sqlite-vec, `pipeline_jobs` queue, entities, settings) with a schema migration runner, startup integrity check, and backup on shutdown
- [ ] **PLT-03**: App works fully offline; no document content leaves the machine without explicit consent (cloud OCR / cloud AI is opt-in and gated)
- [ ] **PLT-04**: Idle memory stays under 300 MB and background indexing is CPU-limited; the embedding model is lazy-loaded on use and unloaded after idle
- [ ] **PLT-05**: The Python sidecar packages (PyInstaller) into a binary that launches and runs from the Tauri shell on a clean machine

### Ingestion

- [ ] **ING-01**: User can point PIOS at one or more folders and have documents continuously, incrementally re-indexed (new / modified detected via filesystem watcher)
- [ ] **ING-02**: Deleted files are detected and their index entries tombstoned so searches don't return ghost results
- [ ] **ING-03**: Exact duplicates are detected by SHA-256 content hash at ingest; only one canonical record surfaces in search, with a "show duplicates" toggle
- [ ] **ING-04**: Cloud-sync placeholder / online-only files (Dropbox SmartSync, OneDrive Files On Demand) are detected and skipped/retried rather than hanging or failing silently
- [ ] **ING-05**: Indexing shows non-blocking progress (count + status); search remains usable while indexing is in progress

### Extraction & OCR

- [ ] **EXT-01**: Text is extracted from PDFs (PyMuPDF primary) and Office documents (MarkItDown; python-docx / openpyxl fallbacks)
- [ ] **EXT-02**: Image-only / scanned pages are OCR'd locally (RapidOCR ONNX) using a scanned-vs-digital heuristic so digital PDFs are never needlessly OCR'd
- [ ] **EXT-03**: Each document shows an OCR quality badge (Good / Fair / Poor) so the user knows when text is unreliable

### Classification & Entities

- [ ] **CLS-01**: Documents are auto-classified into a ~15-type personal taxonomy (passport, insurance, bank statement, property, investment, invoice, medical, warranty, certificate, tax, …) via heuristic rules with a zero-shot upgrade path
- [ ] **CLS-02**: Classification shows a confidence indicator and the user can correct it with one click
- [ ] **ENT-01**: Structured entities are extracted (names, dates, amounts, expiry dates, reference/policy/account numbers)
- [ ] **ENT-02**: Extracted entities are displayed in the document detail pane and are filterable

### Search

- [ ] **SRCH-01**: User can keyword-search documents (SQLite FTS5, BM25 ranking) with highlighted snippets, returning results under 2 seconds at 10,000+ documents
- [ ] **SRCH-02**: User can semantic-search documents using local embeddings (fastembed + bge-small, stored in sqlite-vec) — no cloud required
- [ ] **SRCH-03**: Hybrid search combines keyword + vector + recency + classification signals using Reciprocal Rank Fusion (k=60)
- [ ] **SRCH-04**: User can filter search results by date range, document type, and file type
- [ ] **SRCH-05**: User can save a search (query + filters) as a named collection that re-runs on open

### Browse & UI

- [ ] **UI-01**: User can browse documents in a list view with sortable columns (name, date, type, size)
- [ ] **UI-02**: User can browse documents in a grid view with thumbnail previews
- [ ] **UI-03**: A folder-tree sidebar mirrors indexed folders and filters to the selected folder
- [ ] **UI-04**: Clicking a document opens a detail/preview pane (embedded PDF, image view, text view with search highlights, entity sidebar)
- [ ] **UI-05**: A dashboard shows recent documents, total indexed count, pending-OCR count, and low-confidence count

## v2 Requirements

Deferred to Milestone 1 polish or early Milestone 2. Tracked, not in the current roadmap.

### Search & Quality

- **NDUP-01**: Near-duplicate detection (SimHash over extracted text) with a review queue (no auto-merge)
- **SRCH-06**: Search-within-results refinement for broad queries

### Productivity

- **KEY-01**: Keyboard-first navigation (`/` to search, j/k through results, Enter to open)
- **OCR-04**: Manual OCR retry queue ("re-OCR this document")
- **BULK-01**: Bulk classification edit across multiple selected documents

## Out of Scope

Explicitly excluded for Milestone 1. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| AI Q&A / RAG chat with citations | Milestone 2 — needs solid search + reliable entity extraction first to avoid hallucinated answers |
| Timeline engine (financial / identity / property) | Milestone 4 — depends on multi-type entity data; M1 date/expiry extraction seeds it |
| Finance intelligence (CAS, Demat, MF, net worth, India-specific parsing) | Milestone 5 — complex domain; separate from search |
| Task automation (expiry reminders, Kanban) | Milestone 6 — depends on timeline + reliable entities |
| Plugin framework | Milestone 8 — premature API surface before core is stable |
| Multi-user / sharing | Excluded from product — single-user personal tool |
| Mobile app | Excluded from product — desktop-first |
| Cloud sync / remote access | Excluded from product — contradicts local-first; user may point PIOS at an already-synced folder |
| Direct banking integrations, tax filing, accounting, investment recommendations | Excluded from product — out of mission; human-verifiable insights only |
| Handwriting OCR | Local CPU accuracy is poor; mark low-confidence, offer cloud-OCR opt-in per page |
| Automatic merge of near-duplicates | Lossy and irreversible; surface for human review only |
| Full re-index on every launch | Saturates CPU at 10k docs; incremental only, manual full re-scan in Settings |
| Ollama / heavyweight local LLM running continuously | Violates the <300 MB idle budget; not used in M1 |

## Traceability

Finalized by roadmapper. Phase 1 is the MVP walking skeleton (full end-to-end path). Requirements pulled forward from the original proposal are noted.

| Requirement | Phase | Notes | Status |
|-------------|-------|-------|--------|
| PLT-01 | Phase 1 | Walking Skeleton | Pending |
| PLT-02 | Phase 1 | Walking Skeleton | Pending |
| PLT-05 | Phase 1 | Walking Skeleton — packaging proven in week 1 | Pending |
| ING-01 | Phase 1 | Walking Skeleton | Pending |
| ING-02 | Phase 1 | Walking Skeleton | Pending |
| ING-03 | Phase 1 | Walking Skeleton | Pending |
| ING-04 | Phase 1 | Walking Skeleton | Pending |
| ING-05 | Phase 1 | Walking Skeleton | Pending |
| EXT-01 | Phase 1 | Walking Skeleton — PDF/Office text extraction required for FTS5 to be useful | Pending |
| SRCH-01 | Phase 1 | Walking Skeleton — FTS5 keyword search is the minimum viable search | Pending |
| UI-01 | Phase 1 | Walking Skeleton — list view is the minimum viable browse UI | Pending |
| UI-03 | Phase 1 | Walking Skeleton — folder tree sidebar is part of the navigation skeleton | Pending |
| UI-05 | Phase 1 | Walking Skeleton — dashboard proves end-to-end status visibility | Pending |
| EXT-02 | Phase 2 | OCR + Intelligence | Pending |
| EXT-03 | Phase 2 | OCR + Intelligence | Pending |
| CLS-01 | Phase 2 | OCR + Intelligence | Pending |
| CLS-02 | Phase 2 | OCR + Intelligence | Pending |
| ENT-01 | Phase 2 | OCR + Intelligence | Pending |
| ENT-02 | Phase 2 | OCR + Intelligence | Pending |
| SRCH-02 | Phase 3 | Semantic + Hybrid Search | Pending |
| SRCH-03 | Phase 3 | Semantic + Hybrid Search | Pending |
| SRCH-04 | Phase 3 | Semantic + Hybrid Search | Pending |
| SRCH-05 | Phase 3 | Semantic + Hybrid Search | Pending |
| UI-02 | Phase 4 | Full Browse UI | Pending |
| UI-04 | Phase 4 | Full Browse UI | Pending |
| PLT-03 | Phase 5 | Privacy + Performance Hardening — verified as a system property, not assumed | Pending |
| PLT-04 | Phase 5 | Privacy + Performance Hardening — memory budget verified under load | Pending |

**Coverage:**
- v1 requirements: 27 total
- Mapped to phases: 27
- Unmapped: 0 ✓

**Phase 1 pull-forward rationale (vs. original proposal):**
EXT-01, SRCH-01, UI-01, UI-03, UI-05 were originally proposed in later phases. They are pulled into Phase 1 to satisfy the PROJECT_MODE=mvp walking skeleton requirement — without text extraction, keyword search, and a minimal browse UI, Phase 1 does not deliver a usable end-to-end capability. These are the thinnest slices of each concern that make the skeleton runnable.

---
*Requirements defined: 2026-06-24*
*Last updated: 2026-06-24 — traceability finalized by roadmapper; Phase 1 pull-forward documented*
