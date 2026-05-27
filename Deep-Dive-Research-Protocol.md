# Deep-Dive Research Protocol

> **6-phase methodology for retrieving, reading, verifying, and synthesizing published papers (arXiv, journals, conference proceedings). Domain-agnostic — applicable to any research subject.**

---

## Phase A: Paper Discovery & Multi-Source Retrieval

1. Use `brave_web_search` with arXiv ID or DOI + domain-specific keywords
2. Retrieve from MULTIPLE sources: arXiv abstract page, arXiv HTML full-text, ResearchGate, publisher pages
3. Label ALL content: `[WEB-SEARCH: query]` with retrieval timestamp

## Phase B: Deep Reading via YoBrowser

1. `load_url` to arXiv HTML page
2. `cdp_send` with `Runtime.evaluate` for structured extraction: abstract, sections by heading, equations, references
3. Save ALL extracted text to versioned local file: `<paper_id>_text.txt`
4. Parse bibliography to identify cited papers requiring follow-up

## Phase C: Cross-Paper Retrieval & Synthesis

1. For each relevant cited paper: `brave_web_search` by title/authors
2. Retrieve full text, extract key claims
3. Build comparison matrix — label `[CONSENSUS]`, `[DISPUTED]`, `[SINGLE-SOURCE]`

## Phase D: Quantitative Verification

1. Extract ALL quantitative claims from papers
2. Write independent Python verification scripts for each claim
3. Back-of-envelope sanity checks against known constants
4. Document discrepancies: `[DISCREPANCY: source claims X, verification yields Y]`

## Phase E: Structured Output with Source Labels

Every claim must carry one of:
- `[CODE-EXECUTED]` — Python-verified quantitative result
- `[EXTERNAL-SOURCE: filename]` — derived from specific source file
- `[LLM-INFERRED]` — agent reasoning/synthesis
- `[WEB-SEARCH: query]` — web-retrieved content
- `[CONSENSUS]` / `[DISPUTED]` / `[SINGLE-SOURCE]` — cross-paper agreement labels

## Phase F: Post-Write Audit

1. **Filesystem:** `Test-Path` + `Get-Content -First 5` after every write
2. **Git:** Commit with descriptive message, verify with `git log -1 --oneline`
3. **Claims:** Map every claim to its evidence source
4. **Reproducibility:** Re-execute ALL Python scripts — confirm identical output

---

## Integration with Scholar Pipeline

This protocol is referenced by all 4 scholar STAGE prompts:
- **STAGE-1 (Setup):** Phase 2.5 — Deep-Read Protocol for paper discovery and extraction
- **STAGE-2 (Draft):** Steps 1.2.5-1.2.8 — Quantitative Verification & Cross-Paper Validation
- **STAGE-3 (Review):** Steps 3.5.1-3.5.4 — Cross-Paper Consistency Audit & Reproducibility Gate
- **STAGE-4 (Publish):** Check 4.9 — Methodology Reproducibility Gate

## Source

Complete methodology: [`scholar/RESEARCH-PROTOCOL.md`](https://github.com/rwnq8/prompts/blob/main/scholar/RESEARCH-PROTOCOL.md)
