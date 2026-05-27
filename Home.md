# Prompts System Engineering Wiki

**Purpose:** Central knowledge base for the 3-agent system prompt engineering workspace.
**Wiki URL:** https://github.com/rwnq8/prompts/wiki
**Wiki Git:** `git clone https://github.com/rwnq8/prompts.wiki.git`

## System Overview — 3 Agents

| Agent | System Prompt | Write Sandbox | Role |
|:------|:--------------|:--------------|:-----|
| Projects | `DEFAULT.md` | `G:\My Drive\projects\<name>\` | Primary workhorse — research, code, documents |
| QWAV | `QWAV-DEFAULT.md` | `G:\My Drive\QWAV\` | Portfolio/Program Manager — cross-project coordination |
| Prompts | `META-PROMPTS-AGENT.md` | `G:\My Drive\prompts\` | System prompt factory, architecture, templates |

## Documentation Index

- [Architecture](Architecture) — System taxonomy, slot IDs, sandboxing model, agent roles
- [Agent Configuration](Agent-Configuration) — Agent write boundaries, tool lists, slot IDs
- [GitHub-Native Model](GitHub-Native-Model) — gh CLI reference, deprecation map, labels
- [Cross-Project Learnings](Cross-Project-Learnings) — Lessons L1-L66
- [Deep-Dive Research Protocol](Deep-Dive-Research-Protocol) — 6-phase paper research methodology

## Scholar Pipeline

The 4-stage scholarly research pipeline (`scholar/STAGE-*.md` + `scholar/RESEARCH-PROTOCOL.md`):
1. **STAGE-1-SETUP:** Research planning, source discovery, deep-read protocol
2. **STAGE-2-DRAFT:** Evidence execution, quantitative verification, narrative generation
3. **STAGE-3-REVIEW:** Multi-perspective review, fabrication audit, reproducibility gate
4. **STAGE-4-PUBLISH:** Final assembly, integrity checks, methodology reproducibility

## Key Templates

- `RESEARCH-PROTOCOL.md` — Domain-agnostic 6-phase deep-dive paper methodology
- `STAGE-1-SETUP.md` through `STAGE-4-PUBLISH.md` — Full research pipeline
- `fill_prompt_template` — DoD, charters, checklists, protocols
