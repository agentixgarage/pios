# Feature Research

**Domain:** Local-first desktop personal document intelligence — indexing + search slice (Milestone 1)
**Researched:** 2026-06-24
**Confidence:** MEDIUM (cross-checked against DEVONthink, Paperless-ngx, Recoll, Eagle, Obsidian-with-files community knowledge)

---

## Scope Note

This file covers the **Milestone 1 thin vertical slice only**: folder ingestion, continuous indexing, text extraction, OCR, document classification, entity extraction, keyword/semantic/hybrid search, document browsing, and the dashboard. AI Q&A chat, timeline engine, finance intelligence, and task automation are catalogued as **Anti-Features / Deferred** — do not build them in Milestone 1.

---

## Feature Landscape

### Table Stakes (Users Expect These)

Features users assume exist in any document management tool. Missing these = the product feels broken or unfinished.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| **Folder watch — continuous / incremental re-index** | Every DMS (DEVONthink, Paperless-ngx, Recoll) auto-detects new and changed files. Manual re-scan is a non-starter for daily use. | MEDIUM | Use Python `watchdog` with FSEvents on macOS (scales to 10k+ dirs). inotify on Linux requires sysctl tuning (default watch limit 8192 dirs). Never use kqueue — it opens one fd per file and exhausts file descriptors. On initial scan, make already-indexed docs searchable before the scan completes (incremental commit). |
| **Deleted-file cleanup** | If a file disappears, its index entry must be tombstoned so searches don't surface ghost results. | LOW | Watchdog DELETE events + soft-delete in DB with a grace period (avoid accidental deletes surfacing). |
| **Broad file-type support (PDF, DOCX, XLSX, images, plain text)** | Users drop whatever files they have; a tool that only handles PDFs is a toy. | MEDIUM | MarkItDown covers PDF/DOCX/XLSX/PPTX/HTML/CSV/JSON. PyMuPDF fallback for complex PDFs. python-docx / openpyxl for Office. Image files (JPG, PNG, TIFF) require OCR path. |
| **OCR on scanned/image PDFs** | A meaningful fraction of personal documents (scanned bills, ID copies, insurance docs) are image-only. Non-OCR-ed docs that don't appear in search are a trust-killer. | HIGH | Two-pass approach: attempt embedded text extraction first (fast), fall back to OCR if page is image-only. RapidOCR (ONNX, CPU-only, no GPU needed) is best local option in 2025/2026; Tesseract is the fallback for languages RapidOCR misses. Cloud OCR (Google Vision) as explicit opt-in only. |
| **Full-text keyword search with result snippets** | Users expect to type a word and see highlighted excerpts around the match — not just file names. This is the baseline. | MEDIUM | SQLite FTS5 with BM25 ranking. Snippet extraction via FTS5's `snippet()` function. Highlight matched terms. Show at least 2–3 snippet fragments per result. |
| **Search result count and speed** | Users expect sub-2-second results at 10k+ docs. Long wait with no feedback = broken. | MEDIUM | FTS5 at 10k docs is well under 100ms for keyword queries. Vector/hybrid adds latency; cap candidate set with FTS5 first, then re-rank with vector (the "FTS5 pre-filter → vector re-rank" pattern). |
| **Basic metadata filters on search results** | DEVONthink, Paperless-ngx, and Recoll all offer filter by date, file type, and tag. Users rely on "show me invoices from 2023" style queries. | MEDIUM | At minimum: date range, document type/classification, file type (PDF/image/doc). Implemented as SQL WHERE clauses on the indexed metadata table. |
| **Document type/classification (auto-assign)** | Users should not have to manually file every document. Auto-classification into categories (invoice, passport, bank statement, etc.) is expected in any modern DMS. | HIGH | Zero-shot or few-shot classifier (local LLM via Ollama, or heuristic keyword rules as baseline). Show the assigned type prominently in the document card. |
| **Confidence-aware classification with user correction** | Auto-classification is never 100% accurate. Every tool that does ML classification must let users correct it without friction. | MEDIUM | Show confidence indicator (high / medium / low — not raw percentage). Low-confidence docs flagged in UI. One-click override. Corrections feed back into future scoring (even if just boosting heuristic rules). |
| **Document list and grid browse views** | DEVONthink, Eagle, Paperless-ngx all offer both views. List for dense scanning, grid/thumbnail for visual recall. Users switch between them. | LOW | List: sortable columns (name, date, type, size). Grid: thumbnail (first page preview for PDFs, image preview for images). Default sort = date indexed descending. |
| **Folder/directory tree navigation** | Users understand their folder structure. The tool must not hide it. | LOW | Sidebar tree mirroring indexed folders. Click a folder = filter results to that folder (and sub-folders optionally). |
| **Dashboard: recent activity** | Every DMS shows "recently added" or "recently modified" as the home screen. Users return to their last working context. | LOW | Recent 20 docs with thumbnail + type badge + ingestion timestamp. "Newly indexed since last visit" count badge. |
| **Dashboard: collection counts / stats** | Users want to know the tool is working: "12,430 documents indexed, 3 pending OCR." Recoll and Paperless-ngx both show stats. | LOW | Total docs indexed, docs pending OCR, docs with low-confidence classification, storage size. |
| **Indexing progress indicator** | When ingesting a large folder (hundreds/thousands of docs), users need visual confirmation the tool is working and how much is left. | LOW | Progress bar or status line: "Indexing: 234 / 1,420 documents." Non-blocking — search must remain usable during indexing. |
| **Exact duplicate suppression** | Showing the same document twice in results is confusing. DEVONthink and Recoll both do MD5-based dedup. | LOW | SHA-256 the file content on ingest. Duplicate gets a "duplicate of X" flag; only one canonical record surfaces in search by default with a toggle to show all. |
| **Document detail / preview pane** | Users expect to click a result and see the document without opening an external app. | MEDIUM | Embedded PDF renderer (pdf.js), image viewer, plain-text view for .txt/.md. Show extracted text with search-term highlights. Show extracted entities in a sidebar panel. |

---

### Differentiators (Competitive Advantage)

Features that set PIOS apart from Paperless-ngx (great DMS, no smart local AI) and DEVONthink (macOS-only, expensive, no entity extraction for Indian docs).

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **Hybrid search (keyword + vector + recency + classification boost)** | Pure keyword search misses synonyms and paraphrases; pure vector misses exact terms (account numbers, PAN). Hybrid gets both. No competitor in the personal-use space ships true local hybrid search. | HIGH | FTS5 pre-filter → sqlite-vec cosine re-rank → RRF (Reciprocal Rank Fusion) scoring combining BM25 + cosine + recency decay + classification match bonus. All local, no cloud. |
| **Semantic search over personal documents, local embeddings** | DEVONthink has "AI classification" but not embeddings-based semantic retrieval. Paperless-ngx has no semantic search. Recoll is keyword-only. | HIGH | fastembed + bge-small or all-MiniLM-L6-v2 (ONNX, CPU, ~50 MB model). Embed chunks at ingest time, store in sqlite-vec. Latency: <200ms for 10k docs with FTS5 pre-filter. |
| **Structured entity extraction visible in document card** | No personal DMS surfaces extracted entities (amounts, dates, parties, policy/account numbers) alongside the document. Users have to open docs to find these. | HIGH | Display extracted entities (name, date, amount, expiry date, reference numbers) as chips/tags in the document detail pane and search result cards. Filterable by entity type. |
| **Classification taxonomy tuned for personal/Indian documents** | Generic DMS tools classify "invoice" at best. PIOS targets passport, insurance, bank statement, property, investment, medical, warranty, certificate, tax — categories that matter for a personal knowledge base in the India context. | HIGH | Taxonomy of ~15 top-level types. Heuristic rules for common patterns (PAN format, policy number format) feed into classification. Milestone 1 classification is generic; India-specific entity parsing deferred to Milestone 2+ (Finance Intelligence). |
| **Near-duplicate detection (beyond exact MD5 match)** | Scanned versions of the same document at different resolutions, or a "corrected" invoice re-issued with a typo fix, are near-duplicates that exact hash misses. DEVONthink does not surface near-duplicates. Paperless-ngx has no near-dup detection. | HIGH | SimHash or MinHash over extracted text. Flag docs with similarity > 0.9 as near-duplicates in a "Potential duplicates" review queue. Defer auto-merge. |
| **OCR confidence scoring surfaced to user** | Tesseract and RapidOCR both produce per-page confidence scores. No personal DMS shows this. Users waste time reading documents that OCR'd poorly without knowing it. | MEDIUM | Per-document OCR confidence badge (Good / Fair / Poor). Poor = flag for manual review or cloud-OCR opt-in. Tooltip shows page-level breakdown. |
| **Saved searches / smart collections** | DEVONthink's "Smart Groups" (saved search criteria) are heavily used by power users. Paperless-ngx calls them "Saved Views." Recoll does not have them. For PIOS, smart collections become the foundation for later intelligence features. | MEDIUM | User saves a search with active filters as a named collection. Collection re-runs query on every open (live query, not snapshot). Badge shows count of matching docs. |
| **Keyboard-first search and navigation** | Paperless-ngx keyboard support is minimal (community requested improvement in GitHub discussion #240). DEVONthink has shortcuts but they're not first-class. Power users managing 10k docs want keyboard-driven workflows. | MEDIUM | Global shortcut to open search (Cmd+Space style). j/k navigation through results. Enter to open. `/` to focus search. Bulk select with Shift+click. |
| **Search-while-indexing (partial results available immediately)** | During initial large-folder ingest, users expect to start searching before the full index is built. No personal DMS documents this explicitly. | MEDIUM | FTS5 incremental commit: write index entries in batches of 100-500 docs. Query returns whatever is indexed so far. Show "Indexing in progress — results may be incomplete" banner. |

---

### Anti-Features (Deliberately Excluded from Milestone 1)

Features to explicitly NOT build in Milestone 1. Some are deferred PIOS capabilities; some are traps to avoid.

| Anti-Feature | Why Requested | Why Problematic / Deferred | What to Do Instead |
|--------------|---------------|----------------------------|--------------------|
| **AI Q&A / RAG chat interface** | Users want to ask "when does my passport expire?" and get an answer. Core PIOS value proposition. | Deferred to Milestone 2. Requires reliable entity extraction and citation linking to be trustworthy. Building it before search is solid risks shipping hallucinated answers. | Ship Milestone 1 with search that surfaces the right document. Milestone 2 adds the chat layer on top. |
| **Timeline engine (financial / identity / property)** | Users want a "life events" view. Compelling vision. | Deferred to Milestone 4. Requires structured entity data from many document types and temporal reasoning that needs Milestone 2–3 groundwork. | Extraction of dates/expiry in Milestone 1 seeds the timeline data model. |
| **Finance intelligence (statement parsing, portfolio, net worth)** | Users managing Indian investment documents (CAS, Demat, MF statements) want analytics. | Deferred to Milestone 5. Domain is complex (SEBI formats, CAMS/Karvy, Excel-based CAS) and requires dedicated engineering work separate from search. | India-specific entity types (PAN, policy number) noted in taxonomy for future use. |
| **Task automation (obligation reminders, Kanban)** | "Tell me when my insurance expires" is a natural ask. | Deferred to Milestone 6. Depends on timeline engine and entity extraction being reliable. Premature task automation on poor entity data creates noise and destroys trust. | Expiry date extraction in Milestone 1 seeds the task engine's data model. |
| **Cloud sync / remote access** | Users with multiple devices want docs everywhere. | Excluded from product entirely. Contradicts local-first privacy principle. | Document that the indexed folder can itself live on a synced folder (Dropbox, iCloud Drive) — PIOS watches whatever folder the user points it at. |
| **Multi-user / sharing** | Teams or families want shared access. | Excluded from product entirely. Personal-use-first design; auth/ACL complexity is out of scope. | — |
| **Mobile app** | Access on phone. | Excluded from product entirely. Desktop-first. | — |
| **Real-time everything (live index with sub-second updates)** | Feels responsive. | Complex, high CPU, fights the "idle < 300 MB, CPU-limited" constraint. File watchers already give near-real-time on saves. | Debounce watcher events 2–5 seconds. Batch-commit indexes in 100-doc chunks. Show "1 document pending" status in footer. |
| **Per-word highlighting on every result card** | Looks like Google. | Expensive to compute for all results simultaneously (FTS5 snippet() is fast, but rendering highlighted text for 50 results in a list takes noticeable time). | Compute snippet/highlight for the focused/hovered result; show truncated file name + date for others. Expand on hover. |
| **Full re-index on every launch** | Ensures freshness. | At 10k docs, full re-index takes minutes and saturates CPU. Users will kill the app. | Incremental: track mtime + size in DB. Only re-index changed files. Full re-scan is a manual option in Settings. |
| **Automatic content merging of near-duplicates** | Saves storage. | Lossy and irreversible. Users have been burned by DMS tools that merged documents they needed separate. | Surface near-duplicates for human review; never auto-merge in Milestone 1. |
| **Optical character recognition for handwriting** | Handwritten notes, receipts. | Handwriting OCR accuracy on CPU-only local models (RapidOCR, Tesseract) is poor. Shipping it risks eroding trust in OCR quality. | Mark handwritten pages as "low confidence OCR"; offer cloud-OCR opt-in for those pages only. |
| **Plugin / extension framework** | Extensibility. | Deferred to Milestone 8. Adds API surface area and maintenance burden before core is stable. | Design internal pipeline (extractor → classifier → entity extractor) with clear interfaces; plugin ports can be opened later. |

---

## Feature Dependencies

```
[Folder Watch] ──triggers──> [Incremental Indexer]
    │
    ├──feeds──> [Text Extractor]
    │               └──feeds──> [FTS5 Keyword Index]
    │               └──feeds──> [Embedding Generator] ──feeds──> [sqlite-vec Vector Index]
    │               └──feeds──> [Document Classifier]
    │               └──feeds──> [Entity Extractor]
    │
    └──triggers──> [Dedup Checker (SHA-256 exact + SimHash near-dup)]

[Text Extractor] ──requires──> [OCR Engine (RapidOCR)]   // only for image/scanned pages

[FTS5 Keyword Index]
    └──requires──> [Text Extractor]

[Hybrid Search]
    └──requires──> [FTS5 Keyword Index]
    └──requires──> [sqlite-vec Vector Index]
    └──enhances──> [Search Result Ranking]

[Document Classifier]
    └──requires──> [Text Extractor]  // needs text to classify
    └──enhances──> [Search Result Ranking]  // classification boost in hybrid score
    └──enhances──> [Metadata Filters]  // "type = invoice" filter

[Entity Extractor]
    └──requires──> [Text Extractor]
    └──enhances──> [Metadata Filters]  // filter by entity type
    └──seeds──> [Timeline Engine (Milestone 4)]
    └──seeds──> [Task Engine (Milestone 6)]

[Document Detail / Preview Pane]
    └──requires──> [Text Extractor]
    └──enhances──> [Search Result Snippets]

[Saved Searches / Smart Collections]
    └──requires──> [Metadata Filters]
    └──requires──> [FTS5 Keyword Index]

[Dashboard: Stats]
    └──requires──> [Incremental Indexer]  // counts from DB

[Dashboard: Recent Activity]
    └──requires──> [Incremental Indexer]  // mtime / indexed_at timestamps
```

### Dependency Notes

- **Hybrid Search requires Text Extractor + both indexes:** Do not implement hybrid search UI until both FTS5 and sqlite-vec indexes are populated and queryable. A search that silently falls back to keyword-only is acceptable as interim state; display "Semantic search: building index" if embeddings aren't ready.
- **Document Classifier requires Text Extractor:** Classification runs on extracted text, not raw binary. OCR must complete before classification runs for scanned documents — pipeline order is: extract → OCR (if needed) → classify → extract entities → embed.
- **Dedup Checker can run in parallel with Text Extractor:** SHA-256 is computed on raw file bytes at ingest time, before extraction, so it is not blocked by extraction speed.
- **Near-duplicate detection (SimHash) requires Text Extractor:** SimHash is over extracted text tokens, not raw bytes. Run after extraction completes.
- **Entity Extractor should not block search indexing:** Run entity extraction as a lower-priority background step after FTS5 + vector indexes are written. This keeps the "time to first searchable" latency low.
- **Smart Collections conflict with heavy real-time re-evaluation:** Collections re-run their query on open, not on every document change. Do not add background watchers that re-run all saved searches on every file event — this creates O(collections × events) work.

---

## MVP Definition

### Launch With (Milestone 1)

Minimum viable product for the indexing + search vertical slice.

- [ ] Folder watch: continuous incremental re-index with FSEvents/inotify, deleted-file cleanup
- [ ] Text extraction: MarkItDown primary, PyMuPDF / python-docx / openpyxl fallbacks
- [ ] OCR: RapidOCR (ONNX CPU) for image/scanned pages; Tesseract as language fallback; per-doc confidence badge
- [ ] Exact dedup: SHA-256 content hash at ingest; suppress duplicate in search; "show duplicates" toggle
- [ ] Document classification: ~15-type taxonomy, heuristic + zero-shot; confidence indicator; user override
- [ ] Entity extraction: names, dates, amounts, expiry dates, reference numbers (generic); displayed in document detail pane
- [ ] FTS5 keyword search: BM25 ranking, snippet highlighting, sub-2-second at 10k+ docs
- [ ] Semantic search: local embeddings (bge-small ONNX via fastembed); sqlite-vec store
- [ ] Hybrid search: FTS5 pre-filter → vector re-rank → RRF scoring combining BM25 + cosine + recency + classification
- [ ] Metadata filters: date range, document type, file type (at minimum)
- [ ] Document list view: sortable columns (name, date, type, size)
- [ ] Document grid view: thumbnail previews for PDFs and images
- [ ] Folder tree sidebar: indexed folder navigation
- [ ] Document detail / preview pane: embedded PDF view, image view, text view with search highlight, entity sidebar
- [ ] Dashboard: recent 20 docs, total indexed count, pending OCR count, low-confidence count
- [ ] Indexing progress: non-blocking progress indicator with count; search usable during indexing
- [ ] Saved searches (basic): save current search + filters as a named collection; re-execute on open

### Add After Validation (v1.x / Milestone 1 polish)

Features to add once core indexing + search is working and validated by daily use.

- [ ] Near-duplicate detection (SimHash over extracted text) — trigger: user accumulates 1k+ docs and complains about near-dups in results
- [ ] Keyboard-first navigation (j/k, `/` to search, Enter to open) — trigger: daily use friction is high enough to warrant it
- [ ] OCR retry queue (manual "re-OCR this document" action) — trigger: user notices poor OCR results
- [ ] Bulk edit (assign classification to multiple selected docs) — trigger: user has to correct many classifications at once
- [ ] Search-within-results refinement — trigger: search results for broad queries are too large to scan

### Future Consideration (v2+ / Later Milestones)

- [ ] AI Q&A / RAG chat with citations — Milestone 2
- [ ] Timeline engine — Milestone 4
- [ ] Finance intelligence (India-specific: CAS, Demat, MF) — Milestone 5
- [ ] Task automation (expiry reminders, Kanban) — Milestone 6
- [ ] Plugin framework — Milestone 8

---

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Folder watch + incremental re-index | HIGH | MEDIUM | P1 |
| Text extraction (MarkItDown + fallbacks) | HIGH | LOW | P1 |
| FTS5 keyword search + snippets | HIGH | MEDIUM | P1 |
| OCR (RapidOCR ONNX) | HIGH | HIGH | P1 |
| Document classification (auto + correctable) | HIGH | HIGH | P1 |
| Exact dedup (SHA-256) | MEDIUM | LOW | P1 |
| Metadata filters (date, type, filetype) | HIGH | LOW | P1 |
| Dashboard: recent + stats | HIGH | LOW | P1 |
| Indexing progress indicator | HIGH | LOW | P1 |
| Document detail / preview pane | HIGH | MEDIUM | P1 |
| List + grid browse views | MEDIUM | LOW | P1 |
| Folder tree sidebar | MEDIUM | LOW | P1 |
| Entity extraction display | MEDIUM | HIGH | P1 |
| Semantic search (local embeddings) | HIGH | HIGH | P1 |
| Hybrid search (FTS5 + vector + RRF) | HIGH | HIGH | P1 |
| Saved searches / smart collections | MEDIUM | MEDIUM | P2 |
| OCR confidence badge | MEDIUM | LOW | P2 |
| Near-duplicate detection (SimHash) | MEDIUM | HIGH | P2 |
| Keyboard-first navigation | LOW | MEDIUM | P2 |
| Bulk edit operations | MEDIUM | MEDIUM | P2 |

**Priority key:**
- P1: Must have for Milestone 1 launch
- P2: Should have, add in Milestone 1 polish or early Milestone 2
- P3: Nice to have, future milestones

---

## Competitor Feature Analysis

| Feature | DEVONthink 4 | Paperless-ngx | Recoll | PIOS Milestone 1 Approach |
|---------|--------------|---------------|--------|---------------------------|
| Folder watching | Yes (index + import modes) | Yes (consume folder) | Yes (daemon) | Yes — watchdog FSEvents/inotify |
| File types | Very broad (100+) | PDF, images, Office | Very broad (via plugins) | PDF, images, DOCX, XLSX, PPTX, HTML, CSV, TXT |
| OCR | Yes (ABBYY-backed, Pro only) | Yes (Tesseract) | Via external tools | RapidOCR ONNX (CPU), Tesseract fallback |
| Exact dedup | Yes (smart groups) | No native | Yes (MD5 results) | SHA-256 at ingest |
| Near-dup detection | No | No | No (only MD5 result dedup) | SimHash (v1.x) |
| Auto-classification | Yes (AI-powered) | Yes (ML-powered) | No | Heuristic + zero-shot LLM; ~15 personal doc types |
| User correction of classification | Yes | Yes (correspondents / types) | N/A | Yes — one-click override |
| Keyword search | Yes (Boolean, operators) | Yes (full text) | Yes (Xapian, Boolean, proximity) | FTS5 BM25 with snippets |
| Semantic / vector search | No | No | No | Yes — bge-small ONNX + sqlite-vec |
| Hybrid search | No | No | No | Yes — FTS5 + vector + RRF |
| Filters / facets | Yes (extensive) | Yes (tags, type, correspondent, date) | Limited (file type, date) | Date range, type, file type (expandable) |
| Saved searches | Yes (Smart Groups) | Yes (Saved Views) | No | Yes (basic) |
| Snippet highlighting | Yes | Yes | Yes | Yes — FTS5 snippet() |
| Entity extraction | No | No | No | Yes — names, dates, amounts, ref numbers |
| Grid / list browse | Yes (multiple views) | List only | List only | Both grid (thumbnails) and list |
| Dashboard | Basic | Yes (saved view widgets) | No | Yes — recent + stats |
| Progress indication | Yes | Yes | Yes | Yes — non-blocking progress bar |
| Platform | macOS only | Web (self-hosted) | Linux / macOS / Windows | Tauri (macOS + Windows + Linux) |
| Local-first / offline | Yes | Yes (self-hosted) | Yes | Yes — 100% offline, no cloud required |
| Cost | $99–$199 | Free (self-host) | Free | Free (personal use first) |

---

## Sources

- [DEVONthink 4 — What's New](https://www.devontechnologies.com/apps/devonthink/new)
- [DEVONthink Smart Groups blog post](https://www.devontechnologies.com/blog/20230704-smart-groups)
- [Paperless-ngx Documentation — Basic Usage](https://docs.paperless-ngx.com/usage/)
- [Paperless-ngx Bulk Operations (DeepWiki)](https://deepwiki.com/paperless-ngx/paperless-ngx/6-bulk-operations)
- [Recoll features page](https://www.recoll.org/pages/features.html)
- [Recoll query language docs](https://www.recoll.org//usermanual/webhelp/docs/RCL.SEARCH.LANG.html)
- [Eagle digital asset management](https://en.eagle.cool/)
- [Hybrid Search with SQLite FTS5 + sqlite-vec (Alex Garcia's blog)](https://alexgarcia.xyz/blog/2024/sqlite-vec-hybrid-search/index.html)
- [Hybrid Search: FTS5 + Vector + RRF (ceaksan.com)](https://ceaksan.com/en/hybrid-search-fts5-vector-rrf)
- [watchdog PyPI — FSEvents vs kqueue limitations](https://pypi.org/project/watchdog/)
- [Search filter UX best practices — Algolia](https://www.algolia.com/blog/ux/search-filter-ux-best-practices)
- [Smart Folders as continuous saved searches](https://www.researchsolutions.com/blog/smart-folders-powering-research-workflows-with-continuous-saved-searches)
- [Obsidian Dashboard Navigator plugin](https://forum.obsidian.md/t/plugin-dashboard-navigator/86395)
- [OCR confidence and document classification UX — Nanonets](https://nanonets.com/blog/document-classification/)

---

*Feature research for: PIOS Milestone 1 — Document Vault + Search (indexing + search slice)*
*Researched: 2026-06-24*
