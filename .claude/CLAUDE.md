<!-- GSD:project-start source:PROJECT.md -->

## Project

**Personal Intelligence OS (PIOS)**

PIOS is a local-first desktop application that turns a user's personal document repository (Dropbox, Google Drive sync, OneDrive, local folders, NAS, external drives) into a searchable, organized, intelligent knowledge system. It continuously indexes and OCRs documents, classifies them, extracts structured entities, and enables keyword + semantic search and AI-assisted question answering — with all data staying on the user's machine by default. Built first as a personal tool for the author's own documents, with the longer-term vision of becoming a "personal operating system for life's information."

**Core Value:** The user should never have to remember where a document is, when something expires, or what they paid — they ask PIOS and get an answer that links back to the source document. **If everything else fails, find-and-ask over your own documents must work, locally, with verifiable citations.**

### Constraints

- **Tech stack (Desktop):** Tauri v2 + SvelteKit + Tailwind CSS + TypeScript — chosen for a lightweight native-feeling local-first desktop app.
- **Tech stack (Processing):** Python 3.11+ background workers — filesystem watcher, extraction, classification, analytics engines.
- **Tech stack (Storage):** SQLite (documents, metadata, settings, tasks, entities, alerts); DuckDB (transactions, investments, timelines, analytics — deferred milestones); sqlite-vec as the MVP vector store (no separate vector DB).
- **Performance:** idle memory < 300 MB; background indexing CPU-limited; no heavyweight local models running continuously; search returns results under 2 seconds at 10k+ docs.
- **Privacy:** no document leaves the machine without explicit consent; everything works offline; cloud AI is strictly opt-in.
- **AI augmentation:** AI enhances workflows but core functionality must work without it; every AI insight must cite/link to source documents — no hallucinated conclusions.

<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->

## Technology Stack

## Verdict on Proposed Stack

| Layer | Proposed | Verdict | Notes |
|-------|----------|---------|-------|
| Desktop shell | Tauri v2 + SvelteKit + Tailwind + TS | CONFIRMED | v2.9.6 stable; SvelteKit with adapter-static is the documented pattern |
| Processing | Python 3.11+ background workers | CONFIRMED | Python 3.12 preferred (3.11 EOL Oct 2027, 3.12 is current LTS) |
| IPC boundary | (unspecified) | DECIDED BELOW | FastAPI HTTP sidecar is the correct choice |
| Text extraction | MarkItDown primary + fallbacks | CONFIRMED WITH CAVEATS | MarkItDown 0.x, API-unstable; fallback matrix is critical |
| OCR | embedded text → MarkItDown → cloud | MODIFIED | RapidOCR (ONNX) replaces Tesseract as local OCR layer |
| Vector store | sqlite-vec | CONFIRMED WITH LIMITS NOTED | Brute-force only; fine for 10k docs, plan for 100k+ |
| Analytics DB | DuckDB (deferred) | CONFIRMED | Not needed for M1 |
| Embeddings | Ollama / local models | REFINED | fastembed (ONNX) not Ollama for M1 embeddings |

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Tauri | 2.9.6 | Desktop shell, native window, IPC to frontend | Stable, ~3MB bundle vs Electron's ~96MB; mobile-ready for future; official SvelteKit guide |
| SvelteKit | 2.20.4+ | Frontend UI framework | adapter-static compiles to HTML/JS/CSS; Tauri requires no SSR; Svelte 5 runes are current API |
| Tailwind CSS | 4.x | Utility CSS | Zero-runtime, tiny output; Tauri webview is Chromium/WebKit — full CSS support |
| TypeScript | 5.x | Type safety across frontend | Tauri JS SDK is fully typed |
| Python | 3.12 | Background worker runtime | 3.12 is stable LTS; fastembed requires >=3.10; 3.11 acceptable if needed |
| FastAPI | 0.115+ | HTTP API server in the sidecar | Async-native, auto-docs, OpenAPI schema; the de facto Tauri+Python IPC pattern |
| PyInstaller | 6.x | Bundle Python into single binary for Tauri sidecar | Packages interpreter + dependencies; Tauri `externalBin` points to the output |
| SQLite | 3.45+ (bundled) | Primary storage: documents, metadata, entities, settings | Extension loading requires 3.41+ for sqlite-vec; ship via python `sqlite3` built-in or `pysqlite3` |
| sqlite-vec | 0.1.9 | Vector storage and KNN search | Embedded in SQLite; no separate service; brute-force SIMD KNN adequate for 10k docs |
| fastembed | latest (Mar 2026) | Local ONNX embedding inference | No GPU, no PyTorch, lazy-loads model, ~240MB peak RAM during batch; BAAI/bge-small-en-v1.5 default |
| watchdog | 6.0.0 | Filesystem change events | Cross-platform (FSEvents/inotify/ReadDirectoryChangesW); stable, actively maintained |

### Text Extraction Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| markitdown | 0.1.4 | Primary text extraction → Markdown | First-pass for all doc types: .docx, .pptx, .xlsx, .pdf (text-layer), HTML |
| PyMuPDF (fitz) | 1.27.2.3 | PDF text extraction with structure | Fallback for PDFs where MarkItDown drops formatting; use `get_text("blocks")` for layout-aware extraction |
| python-docx | 1.x | Word document fallback | When MarkItDown produces garbled .docx output (tables, tracked changes) |
| openpyxl | 3.x | Excel fallback | When MarkItDown drops cell types or formulas matter |
| rapidocr-onnxruntime | 1.4.4 | Local OCR for image-only pages | PaddleOCR models via ONNX, no GPU, no system binaries, ~80MB footprint, ~0.2s/page |

### Search and Indexing

| Library | Version | Purpose | Notes |
|---------|---------|---------|-------|
| SQLite FTS5 | built-in | Keyword search with BM25 | Built into SQLite 3.4+; no extra dependency |
| sqlite-vec | 0.1.9 | KNN vector search | `pip install sqlite-vec`; load as SQLite extension |
| Reciprocal Rank Fusion | (algorithm) | Hybrid score fusion | Implemented in Python: `score = 1/(k+rank_fts) + 1/(k+rank_vec)`, k=60 |

### Document Classification and Entity Extraction

| Library | Version | Purpose | Notes |
|---------|---------|---------|-------|
| spaCy | 3.x | NER baseline (names, dates, orgs) | en_core_web_sm is ~12MB; fast CPU inference |
| regex / re | stdlib | Pattern extraction | PAN, policy numbers, amounts — faster than NER for structured patterns |
| fastembed | same | Classification embeddings | Zero-shot classify via cosine similarity to type labels; no separate model needed |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| pnpm | Frontend package management | Faster than npm; Tauri officially recommends |
| uv | Python package/venv management | Fastest Python resolver; replaces pip+venv |
| Rust toolchain (stable) | Tauri build | Required by Tauri; `rustup install stable` |
| PyInstaller | Sidecar build step | `pyinstaller --onefile app.py` then copy to `src-tauri/bin/` |

## Key Architecture Decision: Tauri ↔ Python IPC

| Option | How It Works | Pros | Cons | Verdict |
|--------|-------------|------|------|---------|
| HTTP sidecar | Python runs as FastAPI server on localhost; Tauri frontend calls `fetch("http://127.0.0.1:PORT/...")` | Battle-tested (multiple Tauri v2 template repos); Python and Rust are fully decoupled; easy to test Python layer independently; standard HTTP semantics | Loopback HTTP overhead (~0.5ms/call); one extra port in use | **RECOMMENDED** |
| PyO3 (pytauri) | Python embedded via PyO3 bindings in Tauri Rust binary | Zero IPC overhead; single process | pytauri v0.8.0 is "fairly young," not production-proven; requires libpython available at runtime; complex packaging on macOS | Not for M1 |
| stdin/stdout only | Tauri spawns process, exchanges messages via pipes | Simple; no port | Serialization friction; hard to debug; not well-suited to async RPC | Avoid |

## Embedding Model Decision: fastembed (BAAI/bge-small-en-v1.5)

| Option | RAM at idle | RAM during batch | Inference speed | Verdict |
|--------|------------|------------------|-----------------|---------|
| fastembed + bge-small-en-v1.5 | ~0MB (model unloaded) | ~240MB peak | ~50 emb/sec (1 vCPU) | RECOMMENDED |
| Ollama (nomic-embed-text) | ~200MB+ (server always running) | ~200MB+ | similar | Violates <300MB idle budget |
| sentence-transformers (PyTorch) | 0MB idle | ~500MB+ | slower | Too heavy, PyTorch dependency |

- No GPU required; ONNX Runtime on CPU only.
- No PyTorch dependency (major reduction in sidecar size).
- Model downloaded once to `~/.cache/fastembed/`, not bundled.
- Lazy-loaded: model is loaded only when embedding is requested, not at startup.
- 384-dimensional output (bge-small) is compatible with sqlite-vec.
- Quantized INT8 ONNX model available if 240MB peak is too high (reduces to ~60MB peak).

## OCR Decision: RapidOCR (ONNX) as Local Tier

## sqlite-vec Maturity and Limits at 10k+ Docs

- Current version 0.1.9 (stable) / 0.1.10-alpha.4 (pre-release, as of Mar 2026).
- Brute-force KNN only — no ANN index. ANN is tracked in issue #25, DiskANN is being considered pre-v1.
- SIMD-accelerated (AVX on x86, NEON on ARM). At 384 dimensions and 10k vectors, brute-force KNN executes in milliseconds.
- At 100k docs, still brute-force, but full-table scan over 100k × 384 floats ≈ 146MB of data read per query. This will be slower (estimate 50-200ms) but likely still under the 2s budget.
- At 1M+ docs: brute-force becomes a problem. Not a Milestone 1 concern.

# Pseudo-code for hybrid scoring

# Reciprocal Rank Fusion

## MarkItDown Coverage and Fallback Matrix

| Format | MarkItDown Coverage | Fallback |
|--------|---------------------|---------|
| .docx | Good — body text, headings, basic tables | python-docx for complex tables |
| .pptx | Good — slide text | None needed for M1 |
| .xlsx / .xls | Good — cell values | openpyxl if type fidelity matters |
| .pdf (text layer) | Partial — text only, no structure, no headings | PyMuPDF for structure-aware extraction |
| .pdf (image-only) | Fails silently or produces empty | → OCR pipeline |
| .html | Good | None |
| Images | Requires external LLM (GPT-4o etc.) | → OCR pipeline for image files |
| .txt / .md | Good | None |
| .csv | Good | None |

## Ollama: Deferred to Milestone 2

- Documented as a future dependency
- Not started by the PIOS sidecar
- Cloud AI (Groq) handles the optional OCR fallback only, not general Q&A

## Installation

# --- Frontend (in project root) ---

# --- Python sidecar (in src-python/) ---

# Use uv for faster installs

# Download spaCy model

# Build sidecar

# src-tauri/tauri.conf.json (relevant section)

## Alternatives Considered

| Recommended | Alternative | Why Not |
|-------------|-------------|---------|
| HTTP sidecar (FastAPI) | pytauri / PyO3 | v0.8.0, young project, complex libpython deployment; not production-proven as of M1 |
| fastembed (ONNX) | Ollama for embeddings | Ollama idle RAM (~200MB+) alone eats the budget; separate process; not needed for indexing |
| fastembed (ONNX) | sentence-transformers (PyTorch) | Pulls full PyTorch, ~500MB+ RAM; no benefit over fastembed's ONNX path |
| rapidocr-onnxruntime | Tesseract + pytesseract | Requires OS binary install; breaks PyInstaller bundling; version fragility |
| rapidocr-onnxruntime | PaddleOCR (native) | 1.5GB install (full PyTorch); violates RAM and size constraints |
| sqlite-vec | Chroma / Qdrant / pgvector | All require a separate service process; sqlite-vec embedded in SQLite fits the local-first model |
| SQLite FTS5 | Tantivy / Whoosh | FTS5 is built into SQLite (zero extra dependency); Tantivy is excellent but adds Rust FFI complexity |
| PyMuPDF | pdfplumber / pypdf | PyMuPDF is 10-50x faster; better format coverage; preserves layout metadata |
| watchdog | polling | watchdog uses native OS events (FSEvents/inotify); polling burns CPU; watchdog is the standard |
| SvelteKit adapter-static | React / Vue in Tauri | Official Tauri docs explicitly guide SvelteKit; Svelte 5 is smaller and faster at runtime |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| Electron | ~96MB bundle, high RAM; Tauri solves the same problem at 3MB | Tauri v2 |
| PaddleOCR (full) | 1.5GB install, pulls PyTorch, violates memory constraint | rapidocr-onnxruntime |
| sentence-transformers on PyTorch | ~500MB+ RAM, slow cold start, PyTorch dependency | fastembed (ONNX) |
| Ollama for M1 embeddings | Continuous process overhead exceeds idle budget | fastembed |
| MarkItDown for PDFs (primary) | Does not preserve structure, silently fails on image PDFs | PyMuPDF as PDF primary; MarkItDown for Office docs only |
| Tesseract via pytesseract | OS binary required; breaks PyInstaller bundling | rapidocr-onnxruntime |
| `sys.sqlite3` on macOS | macOS system SQLite disables loadable extensions | `pysqlite3` or Homebrew Python |
| DuckDB for M1 | Not needed until analytics (M2+); adds startup overhead | Add it at M2 boundary |
| Any cloud AI running at startup | Violates offline and privacy constraints | Run cloud calls only behind explicit user consent gates |

## Version Compatibility

| Package | Compatible With | Notes |
|---------|-----------------|-------|
| sqlite-vec 0.1.9 | SQLite 3.41+ | Use pysqlite3 on macOS to get extension loading |
| fastembed latest | Python >=3.10, onnxruntime >=1.16 | Model cached in ~/.cache/fastembed after first run |
| rapidocr-onnxruntime 1.4.4 | onnxruntime >=1.16, Python 3.8+ | Shares onnxruntime with fastembed (version must align) |
| markitdown 0.1.4 | Python 3.10+ | Pin exact version; 0.x may break between releases |
| PyMuPDF 1.27.x | Python 3.10-3.14 | Binary wheels for all platforms; no C compile needed |
| Tauri 2.9.6 | @tauri-apps/api 2.x | Use matching JS/Rust package versions |
| SvelteKit 2.20.4 | @sveltejs/adapter-static, SSR disabled | Set `ssr = false` in root +layout.ts |
| PyInstaller 6.x | Python 3.8-3.13 | Python 3.12 is well-tested target |

## Stack Patterns by Variant

- Use Homebrew Python (`brew install python@3.12`) for sqlite extension loading support.
- Alternatively, use `pysqlite3-binary` which statically links a full SQLite with extensions enabled.
- Tauri produces `.app` and `.dmg` bundles natively; test code signing early.
- Increase RapidOCR worker pool (run in subprocess pool, not async).
- Pre-process images with PIL to normalize DPI to 150-300 before OCR.
- Cache OCR output aggressively — OCR is the bottleneck, not search.
- Evaluate adding an HNSW index on top of sqlite-vec or migrating to Qdrant (in-process mode) or LanceDB.
- sqlite-vec ANN support may land before this milestone is hit — check issue #25 for progress.
- Groq Llama-4 Vision handles scanned documents that RapidOCR struggles with (handwriting, complex layouts).
- Groq API is OpenAI-compatible; use `openai` Python client with `base_url="https://api.groq.com/openai/v1"`.
- Limit to images < 4MB (base64) or < 20MB (URL); resize pages to 1024px wide before sending.

## Sources

- [Tauri v2 Sidecar docs](https://v2.tauri.app/develop/sidecar/) — IPC mechanism, configuration (MEDIUM confidence, official docs fetched Jun 2026)
- [Tauri v2 SvelteKit guide](https://v2.tauri.app/start/frontend/sveltekit/) — adapter-static setup (MEDIUM confidence, official docs)
- [example-tauri-v2-python-server-sidecar](https://github.com/dieharders/example-tauri-v2-python-server-sidecar) — HTTP sidecar pattern (MEDIUM confidence)
- [FastAPI production Tauri article](https://aiechoes.substack.com/p/building-production-ready-desktop) — PyInstaller bundling pattern (LOW confidence)
- [pytauri GitHub](https://github.com/pytauri/pytauri) — PyO3 alternative status (MEDIUM confidence)
- [sqlite-vec Python docs](https://alexgarcia.xyz/sqlite-vec/python.html) — capabilities and macOS gotcha (MEDIUM confidence, official docs fetched Jun 2026)
- [sqlite-vec ANN tracking issue](https://github.com/asg017/sqlite-vec/issues/25) — no ANN yet, DiskANN planned (MEDIUM confidence)
- [sqlite-vec PyPI](https://pypi.org/project/sqlite-vec/) — v0.1.9 current (MEDIUM confidence)
- [fastembed GitHub](https://github.com/qdrant/fastembed) — ONNX, lazy loading, bge-small-en-v1.5 (MEDIUM confidence)
- [fastembed PyPI](https://pypi.org/project/fastembed/) — latest release Mar 2026 (MEDIUM confidence)
- [FastEmbed Qdrant article](https://qdrant.tech/articles/fastembed/) — memory and performance characteristics (MEDIUM confidence)
- [rapidocr-onnxruntime PyPI](https://pypi.org/project/rapidocr-onnxruntime/) — v1.4.4, 14.9MB wheel (MEDIUM confidence)
- [Best OCR Python 2026](https://www.codesota.com/ocr/best-for-python) — comparative OCR analysis (LOW confidence)
- [markitdown GitHub](https://github.com/microsoft/markitdown) — v0.1.4, format coverage, 0.x caveats (MEDIUM confidence)
- [MarkItDown vs Docling PDF deep dive](https://systenics.ai/blog/2025-07-28-pdf-to-markdown-conversion-tools/) — PDF limitations (LOW confidence)
- [PyMuPDF PyPI](https://pypi.org/project/PyMuPDF/) — v1.27.2.3 (MEDIUM confidence)
- [watchdog PyPI](https://pypi.org/project/watchdog/) — v6.0.0 (MEDIUM confidence)
- [Hybrid search FTS5+vec RRF](https://alexgarcia.xyz/blog/2024/sqlite-vec-hybrid-search/index.html) — RRF implementation pattern (MEDIUM confidence)
- [Groq Vision API docs](https://console.groq.com/docs/vision) — Llama-4 vision, 4MB/20MB limits (MEDIUM confidence)

<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->

## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->

## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->

## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->

## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:

- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->

## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
