# FOUNDATION — Whitepaper v0.1  
**An open, verifiable source archive for AI agents (Public Good + Provenance + Legal Clarity)**

**Version:** v0.1  

**Date:** 2026-01-22  

**Status:** Draft  

**Document license:** CC BY 4.0 

**Canonical URL:** [URL](https://raw.githubusercontent.com/sentitrace/foundation/refs/heads/main/MANIFEST.md)

**Repository:** https://github.com/sentitrace/foundation  

> **Inspiration (cultural reference):** FOUNDATION is inspired by Isaac Asimov’s *Foundation* and the idea associated with Hari Seldon: preserve humanity’s knowledge against loss and drift.  
> This is a mission reference, not an affiliation.

---

## Abstract

FOUNDATION is a non-profit public infrastructure: a **versioned registry of primary sources** (public-domain books, open-access works, official documentation, standards, and other authoritative materials) with **verifiable provenance**, optimized for retrieval (RAG and AI agents).

The core problem: today’s LLMs and agents rely on a web-shaped mixture of truth, opinion, duplication, low-quality paraphrase, and AI-generated “slop.” This creates hallucinations, weak attribution, poor reproducibility, and escalating legal and reputational risk. FOUNDATION’s position is simple: **the source of truth is the source itself**—an identifiable edition, translation, publisher, and artifact—plus a transparent chain of custody.

FOUNDATION combines:
1) an **Open Corpus** (public domain and open-licensed sources, freely hosted and mirrored), and  
2) a **Creator Program** for authors/publishers who opt in to allow retrieval use and receive transparent payouts—while FOUNDATION remains non-profit (no equity, no dividends).

---

## 1. Motivation

### 1.1 The retrieval era needs better sources than the web
RAG and agentic systems are only as good as what they retrieve. “More data” is not the bottleneck; **trustworthy, citable, versioned, legally clear data is**. Without it:
- Agents hallucinate or cite unreliable secondary commentary.
- Organizations cannot reproduce results (“Which edition? Which version? Which pipeline?”).
- Legal and compliance uncertainty grows as content usage becomes contested.

### 1.2 “Truth source, not truth opinion”
FOUNDATION is not a knowledge graph of claims. It is a library-like archive of **primary artifacts**:
- *Kant’s Critique of Pure Reason*, edition X, translation Y  
- Einstein’s original paper (or a properly licensed, authoritative scan)  
- Redis documentation v7.2 (official source)  
- Standards/RFCs and normative references

The mission is not to declare truth, but to preserve and serve **verifiable sources**.

---

## 2. Scope

### 2.1 What goes in (policy-level)
FOUNDATION admits content based on:
1) **Legal clarity** (public domain, open license, or explicit opt-in license)
2) **Provenance** (traceable source, stable identifiers, timestamps, hashes)
3) **Anti-slop criteria** (see §6)

FOUNDATION does **not** admit pirated corpora. Existence of piracy is not a basis for a public-good archive.

### 2.2 Initial focus: Public Domain + Creator Program
Phase 1 targets two high-leverage segments:
- **Public domain** works (globally large and immediately usable)
- **Authors/Publishers** opting in via the **Creator Program**

This provides both: an open commons and a creator-friendly legal on-ramp.

---

## 3. System Overview

### 3.1 Two-layer corpus model

**A) Open Corpus (Free)**
- Sources: public domain + open-licensed + official/public documents with redistribution rights
- Hosted and mirrored
- Full text accessible (subject to license)
- Retrieval-ready representations (chunks/embeddings) openly available

**B) Creator Program (Opt-in, licensed)**
- Sources: authors/publishers who grant retrieval rights
- Full text may remain non-public depending on license
- Retrieval is allowed under license terms
- Transparent payouts funded by memberships/sponsorships/grants
- FOUNDATION remains non-profit: no equity, no dividend extraction

Both layers share:
- one provenance standard
- one “work/edition/artifact” identity model
- one citation/verification interface

### 3.2 Primary entities: Work → Edition → Artifact → Chunk

- **Work**: abstract intellectual work (e.g., “Pride and Prejudice”)
- **Edition**: a specific publication/translation (publisher, year, translator, ISBN where applicable)
- **Artifact**: the specific acquired file/scan (PDF/EPUB/HTML), with source URL, retrieval time, hash
- **Chunk**: retrieval unit aligned to anchors for citation (page/section/offset)

This separation is essential for reproducibility and correct citation.

---

## 4. Provenance and Verifiability

FOUNDATION treats provenance like a supply chain:
- Each artifact has `raw_hash` (content addressable).
- Each extraction pipeline has a `pipeline_version` and `pipeline_hash`.
- Each chunk set has `text_hash` + deterministic chunking rules.
- A public append-only **Transparency Log** (optional but recommended) records:
  - when a source was added/updated
  - what changed
  - what pipeline produced the indexed representation

### 4.1 Why verifiability matters
Verifiable provenance enables:
- reproducing results from a specific version
- confirming citations against the original artifact
- building trust policies (“only official docs”, “only public domain”, “only grade-A extraction”)

---

## 5. Retrieval-Optimized Design

FOUNDATION is retrieval-first:
- Semantic search (dense embeddings)
- Optional sparse search (BM25/keyword) for precision
- Filters for license, language, domain, quality grade, time, edition
- Reranking and citation anchoring

A key principle: **categories are UX; provenance and metadata are system reality**. FOUNDATION does not require “one index per category.” It uses logical filtering and views.

### 5.1 Citation anchors
Every retrieved chunk should map back to:
- page number (when meaningful)
- section/chapter heading
- stable offset or structural ID
- artifact hash and edition identity

---

## 6. Anti-Slop Policy (Practical, Enforceable)

“AI slop” is not a moral judgment; it is an operational classification.

Content is rejected or quarantined if it is primarily:
- mass-generated, low-edit, SEO/content-farm material
- duplicative paraphrase of other sources without added value
- provenance-opaque (unknown origin, unstable references)
- intentionally misleading via synthetic “authority cues”

FOUNDATION implements:
- automated detection heuristics + deduplication
- quarantine for borderline cases
- public appeal process
- domain steward review (limited scope, documented decisions)

---

## 7. Legal and Licensing Model

### 7.1 Open Corpus
Only sources with clear redistribution and processing rights:
- public domain (jurisdiction-aware)
- open licenses (e.g., CC BY/CC BY-SA/CC0 where compatible)
- official docs/standards where redistribution is permitted

### 7.2 Creator Program (Indie opt-in)
Creators select a license tier. Example tiers:

1) **RAG-Only**
- FOUNDATION may ingest, chunk, embed, and retrieve content for answering
- Full text is not publicly redistributed
- Responses must include attribution/citation where feasible

2) **RAG + Snippets**
- Same as RAG-Only plus limited snippet display (bounded characters/pages)
- Useful for discovery while protecting full text value

3) **Open**
- Creator chooses an open license; content may move into Open Corpus

Each artifact stores a machine-readable **License Manifest** with permitted actions:
- host / mirror / index / embed / snippet / cite

---

## 8. Creator Payouts (Spotify-like, but non-profit)

FOUNDATION’s payout objective is to:
- pay creators fairly
- resist manipulation and fraud
- remain transparent and auditable
- avoid per-query gaming

### 8.1 Funding sources for payouts
Payout pools may come from:
- institutional memberships (B2B)
- philanthropic sponsorships and grants
- public funding programs
- donations and endowment (long-term)

FOUNDATION itself does not distribute profits to owners (there are none).

### 8.2 Payout mechanics (v0 proposal)
A quarterly payout pool is allocated using **Usage Points** from verified usage.

**Usage Points signals (example):**
- `retrieval_in_context`: a chunk was included in the model context (after spam filtering)
- `citation_event`: the answer included a citation/attribution to the chunk/edition
- `quality_weight`: higher weight for clean-text/high-grade extractions
- `trust_weight`: usage from verified tenants carries more weight than anonymous traffic

**Anti-fraud rules:**
- anomalous usage patterns are discounted or excluded
- verified tenant weighting reduces bot-driven payouts
- public methodology + periodic audits

**Optional fairness enhancement:**
- A portion of pool is **user-centric**: part of a member’s fees go to sources their organization used, reducing “winner-take-all” dynamics.

---

## 9. Governance and Anti-Capture Design

FOUNDATION must be resistant to:
- corporate capture (sponsors controlling content policies)
- political capture (ideological purges)
- internal capture (self-dealing, asset stripping)

### 9.1 Principles
- Sponsors fund; they do **not** control admission decisions.
- Policies are public; decisions are logged.
- Conflicts of interest are disclosed and enforced.
- The commons cannot be closed.

### 9.2 Structural safeguards 
1) **Asset lock** in governing documents  
   - no dividends
   - upon dissolution, assets transfer only to another non-profit with similar mission
2) **Separation of “crown assets”**  
   - trademarks, domain names, root signing keys, canonical registry held by a steward entity
3) **Supermajority for fundamental changes**  
   - mission, licensing model, IP transfers, or corpus policy changes require 80–90% approval + external audit opinion
4) **Term limits and COI enforcement**  
   - rotating board, limited re-election, public COI register
5) **Forkability for Open Corpus**  
   - open licensing and mirroring so the commons cannot be closed

### 9.3 Steward councils
- Domain stewardship councils may exist to advise on ingestion rules and quality, but must operate under transparent, appealable policy.
- An arbitration/appeals body handles disputes with documented outcomes.

---

## 10. Security, Privacy, and Abuse Prevention

### 10.1 Privacy
FOUNDATION minimize prompt/content logging. For payout and auditing:
- store only aggregated or hashed identifiers where possible
- avoid storing user prompts
- log only what is required: `chunk_id`, `tenant_hash`, `timestamp`, `usage_type`, `weights`

### 10.2 Abuse vectors
- payout gaming via bots
- content poisoning and malicious uploads
- prompt injection payloads embedded in documents

Mitigations:
- verified tenant weighting and anomaly detection
- malware scanning for uploaded artifacts
- content sanitation and “prompt injection detection” heuristics
- quarantine + manual review for suspicious items

---

## 11. Roadmap (High-level)

### Phase 0: Founding (0–3 months)
- publish governance charter + ingestion policy + licensing spec
- build MVP: ingest → canonicalize → chunk → embed → query with citations
- seed Open Corpus with public domain works (quality graded)
- onboard initial Creator Program cohort (pilot creators)

### Phase 1: Reliability (3–9 months)
- transparency log and reproducible pipelines
- mirroring strategy and reference registry
- Creator Program payouts v0 with audited methodology
- institutional membership program

### Phase 2: Scale (9–24 months)
- domain expansion (standards/docs, OA papers where legally clean)
- multilingual coverage and improved extraction for complex PDFs
- federation/self-hosting tooling aligned to the standard
- endowment and long-term sustainability

---

## 12. Call to Action

FOUNDATION is seeking:
- **Founding Sponsors** (funding and/or infrastructure credits), with no content control rights  
- **Institutional Members** (libraries, universities, research orgs, responsible-AI teams)  
- **Creators & Publishers** to join the **Creator Program** pilot  
- **Stewards and Maintainers** for domain policies and quality standards

The goal is simple: build a neutral, verifiable, legally sound source layer for the AI era—owned by no corporation, captured by no ideology, and designed for public benefit.

---

## Appendix A — Minimal Metadata (Proposal)

**Work**
- `work_id`, `title`, `authors[]`, `original_language`, `topics[]`

**Edition**
- `edition_id`, `work_id`, `publisher`, `published_year`, `translator`, `isbn`, `jurisdiction_notes`

**Artifact**
- `artifact_id`, `edition_id`, `source_url`, `source_org`, `retrieved_at`, `raw_hash`, `file_format`, `license_manifest`, `quality_grade`

**Chunk**
- `chunk_id`, `artifact_id`, `anchor` (page/section/offset), `text_hash`, `embedding_model`, `pipeline_version`, `domain_tags[]`, `language`

---

## Appendix B — Suggested “How to Cite” 

FOUNDATION Consortium (2026). *FOUNDATION Whitepaper v0.1: An open, verifiable source archive for AI agents.* Version 0.1, 2026-01-22. https://raw.githubusercontent.com/sentitrace/foundation/refs/heads/main/MANIFEST.md

---
