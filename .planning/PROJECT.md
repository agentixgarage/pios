# Personal Intelligence OS (PIOS)

## What This Is

PIOS is a local-first desktop application that turns a user's personal document repository (Dropbox, Google Drive sync, OneDrive, local folders, NAS, external drives) into a searchable, organized, intelligent knowledge system. It continuously indexes and OCRs documents, classifies them, extracts structured entities, and enables keyword + semantic search and AI-assisted question answering — with all data staying on the user's machine by default. Built first as a personal tool for the author's own documents, with the longer-term vision of becoming a "personal operating system for life's information."

## Core Value

The user should never have to remember where a document is, when something expires, or what they paid — they ask PIOS and get an answer that links back to the source document. **If everything else fails, find-and-ask over your own documents must work, locally, with verifiable citations.**

## Requirements

### Validated

(None yet — ship to validate)

### Active

<!-- Milestone 1 = thin vertical slice: Document Vault + Search working end-to-end. Later capabilities deferred to subsequent milestones (see Out of Scope → deferred). -->

- [ ] User can point PIOS at one or more folders and have documents continuously indexed (new / modified / deleted detected)
- [ ] User's documents have text extracted (MarkItDown primary; PyMuPDF / python-docx / openpyxl fallbacks)
- [ ] Scanned / image documents are OCRed (embedded PDF text → MarkItDown → cloud vision fallback)
- [ ] Documents are auto-classified into types (passport, insurance, bank statement, property, investment, invoice, medical, warranty, certificate, tax)
- [ ] Structured entities are extracted (names, addresses, PAN, policy/account numbers, dates, amounts, expiry dates)
- [ ] User can keyword-search documents (SQLite FTS5)
- [ ] User can semantic-search documents (sqlite-vec, local embeddings)
- [ ] Hybrid search combines keyword + vector + recency + classification scores
- [ ] User can browse documents (grid / list / folder views) and a dashboard of recent activity
- [ ] All of the above works fully offline with no document leaving the machine

### Out of Scope

**Excluded from the product entirely (per PRD §6):**
- Multi-user support — single-user personal tool
- Mobile app — desktop-first
- Cloud sync — local-first principle
- Direct banking integrations — privacy + scope
- Tax filing / accounting — not the product's job
- Investment recommendations — human-verifiable insights only, no advice

**Deferred to later milestones (in scope for the product, not milestone 1):**
- AI Assistant chat / Q&A with source citations (PRD Phase 3) — *next milestone*
- Timeline engine (financial / property / identity / general) (PRD Phase 4)
- Finance intelligence engine: statement extraction, portfolio, cashflow, net worth, allocation (PRD Phase 5)
- Task engine: auto-created obligations, Kanban/calendar (PRD Phase 6)
- Reports & dashboards (PRD Phase 7)
- Plugin framework (PRD Phase 8)
- Installer / onboarding / cross-platform packaging polish — personal-use-first; productize later

## Context

- **Source of truth:** A complete PRD v1.0 (Personal Intelligence OS) authored by the user defines vision, architecture, pipeline, screens, project structure, and an 8-phase plan. This PROJECT.md scopes a *thin vertical slice* as the first milestone rather than the full MVP.
- **Finance domain is India-centric:** entities and document types include PAN, CAS statements, Demat statements, mutual fund statements, property tax receipts, EMIs. This shapes classification and extraction work in the deferred finance milestone.
- **Intended user:** the author first (professional managing own documents). Personas (professionals, families, and future family-office/wealth-manager users) inform direction but not milestone-1 polish.
- **Document volume target:** repository scale of 10,000+ documents must remain performant.

## Constraints

- **Tech stack (Desktop):** Tauri v2 + SvelteKit + Tailwind CSS + TypeScript — chosen for a lightweight native-feeling local-first desktop app.
- **Tech stack (Processing):** Python 3.11+ background workers — filesystem watcher, extraction, classification, analytics engines.
- **Tech stack (Storage):** SQLite (documents, metadata, settings, tasks, entities, alerts); DuckDB (transactions, investments, timelines, analytics — deferred milestones); sqlite-vec as the MVP vector store (no separate vector DB).
- **Performance:** idle memory < 300 MB; background indexing CPU-limited; no heavyweight local models running continuously; search returns results under 2 seconds at 10k+ docs.
- **Privacy:** no document leaves the machine without explicit consent; everything works offline; cloud AI is strictly opt-in.
- **AI augmentation:** AI enhances workflows but core functionality must work without it; every AI insight must cite/link to source documents — no hallucinated conclusions.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| First milestone = thin vertical slice (Document Vault + Search end-to-end) rather than full MVP | Get a working, usable app fast and lowest-risk; layer AI / timeline / finance / tasks as later milestones | — Pending |
| AI providers: local-first, cloud optional (default Ollama / local embeddings; Groq & other cloud behind explicit opt-in) | Maximizes the privacy-first design principle; keeps core working offline | — Pending |
| Build for personal use first; defer installer / cross-platform / onboarding polish | Prioritize working features over distribution until the tool proves itself | — Pending |
| sqlite-vec as MVP vector store (over a separate vector DB) | Keeps storage in one place, no extra service to run, fits low-resource target | — Pending |
| Tauri v2 + SvelteKit desktop shell | Lightweight, native-feeling, local-first; small footprint vs Electron | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-06-24 after initialization*
