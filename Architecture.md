# Architecture

**Last updated:** 2026-05-27 | **Source:** `G:\My Drive\prompts\`

## System Overview

The prompts system is a 3-agent factory for system prompt engineering. Each agent has a defined role, write boundary, tool set, and system prompt source.

## 9-Layer Architecture Model

```
┌─────────────────────────────────────────────────┐
│  9. GitHub Layer — Wiki, Issues, Projects, Releases │
├─────────────────────────────────────────────────┤
│  8. Deployment Layer — DeepChat DB, app-settings, skills │
├─────────────────────────────────────────────────┤
│  7. Tools Layer — Python, File I/O, Git, Web Search, YoBrowser │
├─────────────────────────────────────────────────┤
│  6. Templates Layer — DoD, charters, checklists (fill_prompt_template) │
├─────────────────────────────────────────────────┤
│  5. Skills Layer — 7 on-demand workflow skills (skill_view) │
├─────────────────────────────────────────────────┤
│  4. Subagent Layer — EXPLORER, IMPLEMENTER, REVIEWER slots │
├─────────────────────────────────────────────────┤
│  3. Agent Config Layer — PROJECTS-AGENT, PROMPTS-AGENT, QWAV-AGENT │
├─────────────────────────────────────────────────┤
│  2. System Prompt Layer — DEFAULT.md, META-PROMPT-DEEPSEEK.md, QWAV-DEFAULT.md │
├─────────────────────────────────────────────────┤
│  1. Core Rules Layer — Rules 1-14 (verification, anti-fabrication, git hygiene) │
└─────────────────────────────────────────────────┘
```

### Layer Details

| Layer | Description | Key Files |
|:------|:------------|:----------|
| **1. Core Rules** | Inviolable operating rules embedded in every prompt | Rules 1-14 (see DEFAULT.md §1) |
| **2. System Prompts** | The full prompt loaded into each agent at session start | `DEFAULT.md`, `META-PROMPT-DEEPSEEK.md`, `QWAV-DEFAULT.md` |
| **3. Agent Configs** | Deployment configs mapping prompts to DeepChat agents | `agents/PROJECTS-AGENT.md`, `PROMPTS-AGENT.md`, `QWAV-AGENT.md` |
| **4. Subagents** | Delegate slots for parallel/chain execution | `agents/subagents/EXPLORER-SUBAGENT.md`, `IMPLEMENTER-SUBAGENT.md`, `REVIEWER-SUBAGENT.md` |
| **5. Skills** | On-demand workflow knowledge loaded via `skill_view()` | `skills/` (7 skills, see Skill Catalog below) |
| **6. Templates** | Reusable prompt templates via `fill_prompt_template` | `templates/` (DoD, charters, handoff, closeout, etc.) |
| **7. Tools** | Runtime capabilities available to agents | Python, File I/O, Git, brave_web_search, YoBrowser, gh CLI |
| **8. Deployment** | How prompts reach the running DeepChat instance | `agent.db` (SQLite), `app-settings.json`, `%APPDATA%\DeepChat\skills\` |
| **9. GitHub** | Project management, documentation, and collaboration | Wiki, Issues, Projects, Releases, Discussions |

## Agent Taxonomy

| Agent | Slot ID | System Prompt | Write Boundary | Role |
|:------|:--------|:--------------|:---------------|:-----|
| **Projects** | slot-mp80dr5g-oh9g | `DEFAULT.md` | `G:\My Drive\projects\<name>\` | Research, code, documents — the primary workhorse |
| **Prompts** | slot-mp80e4mj-5s1l | `META-PROMPT-DEEPSEEK.md` | `G:\My Drive\prompts\` | System prompt factory, architecture design, templates |
| **QWAV** | (varies) | `QWAV-DEFAULT.md` | `G:\My Drive\QWAV\` | Portfolio/Program Manager — cross-project coordination |

## Subagent Slots

Each agent can delegate tasks to subagent clones via `subagent_orchestrator`:

| Subagent | Role | Tool Reliability | Strategy |
|:---------|:-----|:-----------------|:---------|
| **EXPLORER** (self) | Divergent thinking, brainstorming, edge-case discovery | ~35% file I/O | TEXT-ONLY — all inputs must be inline |
| **IMPLEMENTER** (slot-mp80dr5g-oh9g) | Convergent execution, drafting from specs | ~35% file I/O | TEXT-ONLY — parent handles all file I/O and git |
| **REVIEWER** (slot-mp80e4mj-5s1l) | Blind validation, reader testing, fabrication audit | ~35% file I/O | TEXT-ONLY — full content must be inline |

**Chaining Pattern:** EXPLORER → IMPLEMENTER → REVIEWER → Parent saves output.

## Sandboxing Model

Each agent is confined to its write boundary:
- **Projects** cannot write to `G:\My Drive\prompts\` or `G:\My Drive\QWAV\`
- **Prompts** (META-PROMPT) works only within `G:\My Drive\prompts\`
- **QWAV** operates within `G:\My Drive\QWAV\`

Cross-boundary work requires agent handoff via the user or structured delegation.

## Skill Catalog (7 Skills)

| Skill | Trigger | Description |
|:------|:--------|:------------|
| `template-catalog` | Finding prompt templates | Index of all `fill_prompt_template` templates |
| `git-hygiene` | Git errors or branch issues | Git recovery workflows and best practices |
| `email-composer` | Composing email prompts | Email generation workflows and templates |
| `cloudflare-deployer` | Deploying to Cloudflare | Worker deployment, R2, Vectorize, cron triggers |
| `publication-publisher` | Publishing to Zenodo/GitHub | Publication pipeline, DOI minting, release creation |
| `github-manager` | Managing GitHub Issues/PRs | gh CLI workflows, issue triage, project boards |
| `closeout-manager` | Closing out a session | Audit trail export, decision log, R2 snapshot |

Skills are installed at `%APPDATA%\DeepChat\skills\<name>\SKILL.md`. They load on demand via `skill_view()` and unload after use.

## Deployment Protocol

### Source → Database Pipeline

```
G:\My Drive\prompts\DEFAULT.md              ──→ agent.db (Projects agent)
G:\My Drive\prompts\META-PROMPT-DEEPSEEK.md ──→ agent.db (Prompts agent)
G:\My Drive\prompts\QWAV-DEFAULT.md         ──→ agent.db (QWAV agent)
G:\My Drive\prompts\skills\                 ──→ %APPDATA%\DeepChat\skills\
G:\My Drive\prompts\app-settings.json       ──→ %APPDATA%\DeepChat\app-settings.json
```

### Verification Steps

1. Check `agent.db` — `SELECT name, length(system_prompt) FROM agents WHERE agent_type='deepchat'`
2. Check skills — `Test-Path "$env:APPDATA\DeepChat\skills\<name>\SKILL.md"`
3. Check `app-settings.json` — verify `default_system_prompt` key
4. **Restart DeepChat** after any prompt or skill change (templates require restart to activate)

### Optimized Settings Mirror

`optimized-settings/` is a deployment staging directory that mirrors the live DeepChat configuration:
- `optimized-settings/system-prompts/` → agent prompts
- `optimized-settings/skills/` → skill SKILL.md files
- `optimized-settings/templates/` → prompt templates
- `optimized-settings/agents/` → agent configuration docs
- `optimized-settings/config/` → MCP, ACP, and model configs

## File Structure

```
G:\My Drive\prompts\
├── DEFAULT.md                    # Projects agent system prompt (v2.0-TRIMMED, ~10K)
├── META-PROMPT-DEEPSEEK.md       # Prompts agent system prompt (v4.6, ~41K)
├── QWAV-DEFAULT.md               # QWAV agent system prompt (v2.1, ~35K)
├── prompts.json                  # Auto-generated template registry
├── agents/
│   ├── PROJECTS-AGENT.md         # Deployment config for Projects
│   ├── PROMPTS-AGENT.md          # Deployment config for Prompts
│   ├── QWAV-AGENT.md             # Deployment config for QWAV
│   ├── SUBAGENT-REFERENCE.md     # Parent-facing subagent reference
│   ├── SYSTEM-PROMPT-SIZING.md   # Sizing guide
│   └── subagents/
│       ├── EXPLORER-SUBAGENT.md
│       ├── IMPLEMENTER-SUBAGENT.md
│       └── REVIEWER-SUBAGENT.md
├── templates/                    # fill_prompt_template templates
├── skills/                       # Skill source files (7 skills)
├── tools/                        # system_audit.py and utilities
├── optimized-settings/           # Deployment staging mirror
├── scholar/                      # Research pipeline (STAGE-1 through STAGE-4)
├── email/                        # Email agent templates
├── pdf/                          # PDF builder resources
└── .github/                      # GitHub workflows
```
