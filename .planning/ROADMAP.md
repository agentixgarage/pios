# Roadmap: PIOS — Document Vault + Search (Milestone 1)

## Overview

PIOS Milestone 1 delivers a local-first desktop document vault with continuous indexing, full-text and semantic search, classification, and entity extraction — all running offline on the user's machine. The build order is dependency-driven: Phase 1 proves the entire Tauri↔Python↔SQLite→FTS5→UI path as a walking skeleton, so every subsequent phase layers intelligence and polish onto a system that already runs end-to-end. Phase 2 adds OCR and document intelligence. Phase 3 completes search with vector/hybrid capabilities. Phase 4 adds the full browse and preview UI. Phase 5 hardens privacy and performance constraints before the milestone ships.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

- [ ] **Phase 1: Walking Skeleton** - Tauri shell + Python sidecar + SQLite + watchdog ingestion + FTS5 keyword search + list browse; proves end-to-end path
- [ ] **Phase 2: OCR + Intelligence** - OCR for scanned documents, classification into 15-type taxonomy, entity extraction displayed in document detail
- [ ] **Phase 3: Semantic + Hybrid Search** - Local vector embeddings, RRF hybrid search, metadata filters, saved searches; sub-2s at 10k docs
- [ ] **Phase 4: Full Browse UI** - Grid view with thumbnail previews, document detail/preview pane with entity sidebar
- [ ] **Phase 5: Privacy + Performance Hardening** - Offline consent gate, memory budget enforcement, packaging verification on clean machine

## Phase Details

### Phase 1: Walking Skeleton
**Goal**: A running desktop app where the user can point PIOS at a folder, watch documents get indexed continuously, and keyword-search results in a list view — with the full Tauri↔Python↔SQLite↔FTS5↔UI path proven and the sidecar packaged into a binary that launches on a clean machine.
**Mode:** mvp
**Depends on**: Nothing (first phase)
**Requirements**: PLT-01, PLT-02, PLT-05, ING-01, ING-02, ING-03, ING-04, ING-05, EXT-01, SRCH-01, UI-01, UI-03, UI-05
**Success Criteria** (what must be TRUE):
  1. User opens the app on a clean machine, points it at a folder containing PDFs and Office documents, and sees them appear in a list view with name, date, type, and size columns — without any manual Python environment setup.
  2. New documents dropped into the watched folder appear in the list within a few seconds (watchdog detects, pipeline ingests); deleted files disappear from results on next search.
  3. User types a keyword into the search bar and gets FTS5-ranked results with highlighted snippets under 2 seconds with 1,000+ documents indexed.
  4. A folder-tree sidebar shows the indexed folder structure and clicking a folder filters the list to that folder's contents.
  5. The dashboard shows total indexed document count, pending count, and recent documents, updating while background indexing continues.
**Plans**: TBD
**Research flags**: PyInstaller + Tauri sidecar packaging must be built and tested on a clean machine in week 1 (pitfall: packaging failures only surface at build time). onnxruntime version pinning for fastembed + rapidocr must be validated in the bundle. macOS pysqlite3-binary in PyInstaller bundle needs validation.

---

### Phase 2: OCR + Intelligence
**Goal**: Every document in the vault has extracted text (or OCR'd text for scanned/image pages), a classification label with confidence indicator, and structured entities — all visible in the document detail pane, with the user able to correct a misclassified document in one click.
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: EXT-02, EXT-03, CLS-01, CLS-02, ENT-01, ENT-02
**Success Criteria** (what must be TRUE):
  1. A scanned PDF or image-only document gets OCR'd locally (RapidOCR ONNX) and its text becomes searchable; digital PDFs are never needlessly re-OCR'd (scanned-vs-digital heuristic applied).
  2. Each document shows an OCR quality badge (Good / Fair / Poor) so the user can identify when extracted text may be unreliable.
  3. Every document is auto-classified into a type from the 15-type personal taxonomy (passport, insurance, bank statement, invoice, tax, medical, etc.) with a confidence indicator; misclassified documents can be corrected with one click.
  4. Extracted entities (names, dates, amounts, expiry dates, reference/policy/account numbers) are displayed in the document detail pane and are filterable.
**Plans**: TBD
**Research flags**: RapidOCR memory and accuracy on realistic Indian documents (PAN card, CAS statement, bank statement — multi-page, Hindi+English) is unvalidated (~80MB / ~0.2s/page is from PyPI docs). Spike with realistic documents before committing the OCR pipeline. Validate peak RAM during batch OCR run.

---

### Phase 3: Semantic + Hybrid Search
**Goal**: Search combines keyword, vector, and recency signals using RRF fusion so a query like "insurance premium 2023" returns the most relevant documents even when exact keywords don't match — and results are filterable by date, type, and file format, with frequently-used searches saveable as named collections.
**Mode:** mvp
**Depends on**: Phase 2
**Requirements**: SRCH-02, SRCH-03, SRCH-04, SRCH-05
**Success Criteria** (what must be TRUE):
  1. User can run a semantic search query (no exact keyword match required) and get relevant results via local embeddings (fastembed + bge-small-en-v1.5 stored in sqlite-vec) — no internet connection required.
  2. Hybrid search (FTS5 BM25 + vector cosine + recency + classification boost via RRF k=60) returns better-ranked results than keyword-only; results stay under 2 seconds at 10,000+ indexed documents.
  3. User can filter any search by date range, document type, and file type, with filters combining correctly.
  4. User can save a query+filters combination as a named collection and re-open it to re-run the same search with current results.
**Plans**: TBD
**Research flags**: sqlite-vec brute-force KNN at 10k × 384-dim is estimated safe (<20ms) but not benchmarked on target hardware. Run synthetic benchmark early in this phase before building hybrid fusion on top. Embedding model must lazy-load on first use and unload after 30 minutes of idle (gc.collect()) to stay within 300MB idle budget — validate with memory profiler.

---

### Phase 4: Full Browse UI
**Goal**: Users can browse their document vault in a grid view with visual thumbnails and open any document in a detail/preview pane that renders the document inline alongside extracted entities — making the vault feel like a real desktop application, not a list of filenames.
**Mode:** mvp
**Depends on**: Phase 3
**Requirements**: UI-02, UI-04
**Success Criteria** (what must be TRUE):
  1. User can switch to grid view and see document thumbnail previews that distinguish PDFs, images, and Office documents visually.
  2. User can click any document and open a detail pane that renders the document inline (embedded PDF view, image view, or text view with search highlights) without leaving the app.
  3. The document detail pane shows extracted entities in a sidebar (names, dates, amounts, expiry dates) alongside the document preview, allowing the user to verify classification and entity extraction at a glance.
**Plans**: TBD
**Research flags**: pdf.js in Tauri WebKit (macOS) has known rendering edge cases for complex PDFs. Spike to confirm embedded preview is viable or design OS Quick Look fallback before committing to full pane implementation.
**UI hint**: yes

---

### Phase 5: Privacy + Performance Hardening
**Goal**: The app demonstrably stays within its resource and privacy constraints: idle memory under 300 MB, no document content leaving the machine without consent, background indexing CPU-limited, and the packaged binary verified to run correctly on a clean machine — so the milestone can ship with confidence.
**Mode:** mvp
**Depends on**: Phase 4
**Requirements**: PLT-03, PLT-04
**Success Criteria** (what must be TRUE):
  1. App memory at idle (no active indexing, no embedding model loaded) stays under 300 MB as measured by a memory profiler; embedding model unloads after 30 minutes idle and memory returns to baseline.
  2. Any feature that would send document content to a cloud service (cloud OCR, cloud AI) is gated behind an explicit opt-in consent prompt; all core features work with no network connection.
  3. Background indexing runs with CPU limiting so the machine remains responsive during a full re-index of 10,000+ documents.
  4. The packaged PyInstaller sidecar binary launches correctly from the Tauri shell on a clean machine (no Python/system dependencies) and shuts down gracefully via stdin signal.
**Plans**: TBD

---

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Walking Skeleton | 0/TBD | Not started | - |
| 2. OCR + Intelligence | 0/TBD | Not started | - |
| 3. Semantic + Hybrid Search | 0/TBD | Not started | - |
| 4. Full Browse UI | 0/TBD | Not started | - |
| 5. Privacy + Performance Hardening | 0/TBD | Not started | - |
