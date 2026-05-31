# Architecture

**Last updated:** 2026-05-31 (v3) | **Source:** `G:\My Drive\prompts\`

## System Overview

The prompts system is a 3-agent factory for system prompt engineering. Each agent has a defined role, write boundary, tool set, and system prompt source.

## 9-Layer Architecture Model

```
+-------------------------------------------------+
|  9. GitHub Layer -- Wiki, Issues, Projects, Releases |
+-------------------------------------------------+
|  8. Deployment Layer -- DeepChat DB, app-settings, skills |
+-------------------------------------------------+
|  7. Tools Layer -- Python, File I/O, Git, Web Search, YoBrowser |
+-------------------------------------------------+
|  6. Templates Layer -- DoD, charters, checklists (fill_prompt_template) |
+-------------------------------------------------+
|  5. Skills Layer -- 9 on-demand workflow skills (skill_view) |
+-------------------------------------------------+
|  4. Subagent Layer -- EXPLORER, IMPLEMENTER, REVIEWER slots |
+-------------------------------------------------+
|  3. Agent Config Layer -- PROJECTS-AGENT, PROMPTS-AGENT, QWAV-AGENT |
+-------------------------------------------------+
|  2. System Prompt Layer -- DEFAULT.md, META-PROMPT-DEEPSEEK.md, QWAV-DEFAULT.md |
+-------------------------------------------------+
|  1. Core Rules Layer -- Rules 1-14 (verification, anti-fabrication, git hygiene) |
+-------------------------------------------------+
```

### Layer Details

| Layer | Description | Key Files |
|:------|:------------|:----------|
| **1. Core Rules** | Inviolable operating rules embedded in every prompt | Rules 1-14 (see DEFAULT.md SS1) |
| **2. System Prompts** | The full prompt loaded into each agent at session start | `DEFAULT.md`, `META-PROMPT-DEEPSEEK.md`, `QWAV-DEFAULT.md` |
| **3. Agent Configs** | Deployment configs mapping prompts to DeepChat agents | `agents/PROJECTS-AGENT.md`, `PROMPTS-AGENT.md`, `QWAV-AGENT.md` |
| **4. Subagents** | Delegate slots for parallel/chain execution | `agents/subagents/EXPLORER-SUBAGENT.md`, `IMPLEMENTER-SUBAGENT.md`, `REVIEWER-SUBAGENT.md` |
| **5. Skills** | On-demand workflow knowledge loaded via `skill_view()` | `skills/` (9 skills, see Skill Catalog below) |
| **6. Templates** | Reusable prompt templates via `fill_prompt_template` | `templates/` (DoD, charters, handoff, closeout, etc.) |
| **7. Tools** | Runtime capabilities available to agents | Python, File I/O, Git, brave_web_search, YoBrowser, gh CLI |
| **8. Deployment** | How prompts reach the running DeepChat instance | `agent.db` (SQLite), `app-settings.json`, `%APPDATA%\DeepChat\skills\` |
| **9. GitHub** | Project management, documentation, and collaboration | Wiki, Issues, Projects, Releases, Discussions |

## Agent Taxonomy

| Agent | Slot ID | System Prompt | Write Boundary | Role |
|:------|:--------|:--------------|:---------------|:-----|
| **Projects** | slot-mp80dr5g-oh9g | `DEFAULT.md` | `G:\My Drive\projects\<name>\` | Research, code, documents -- the primary workhorse |
| **Prompts** | slot-mp80e4mj-5s1l | `META-PROMPT-DEEPSEEK.md` | `G:\My Drive\prompts\` | System prompt factory, architecture design, templates |
| **QWAV** | (varies) | `QWAV-DEFAULT.md` | `G:\My Drive\QWAV\` | Portfolio/Program Manager -- cross-project coordination |

## Subagent Slots

Each agent can delegate tasks to subagent clones via `subagent_orchestrator`:

| Subagent | Role | Tool Reliability | Strategy |
|:---------|:-----|:-----------------|:---------|
| **EXPLORER** (self) | Divergent thinking, brainstorming, edge-case discovery | ~35% file I/O | TEXT-ONLY -- all inputs must be inline |
| **IMPLEMENTER** (slot-mp80dr5g-oh9g) | Convergent execution, drafting from specs | ~35% file I/O | TEXT-ONLY -- parent handles all file I/O and git |
| **REVIEWER** (slot-mp80e4mj-5s1l) | Blind validation, reader testing, fabrication audit | ~35% file I/O | TEXT-ONLY -- full content must be inline |

**Chaining Pattern:** EXPLORER -> IMPLEMENTER -> REVIEWER -> Parent saves output.

## Sandboxing Model

Each agent is confined to its write boundary:
- **Projects** cannot write to `G:\My Drive\prompts\` or `G:\My Drive\QWAV\`
- **Prompts** (META-PROMPT) works only within `G:\My Drive\prompts\`
- **QWAV** operates within `G:\My Drive\QWAV\`

Cross-boundary work requires agent handoff via the user or structured delegation.

## Skill Catalog (9 Skills)

| Skill | Trigger | Description |
|:------|:--------|:------------|
| `template-catalog` | Finding prompt templates | Index of all `fill_prompt_template` templates |
| `git-hygiene` | Git errors or branch issues | Git recovery workflows and best practices |
| `email-composer` | Composing email prompts | Email generation workflows and templates |
| `cloudflare-deployer` | Deploying to Cloudflare | Worker deployment, R2, Vectorize, cron triggers |
| `publication-publisher` | Publishing to Zenodo/GitHub | Publication pipeline, DOI minting, release creation |
| `github-manager` | Managing GitHub Issues/PRs | gh CLI workflows, issue triage, project boards |
| `closeout-manager` | Closing out a session | Audit trail export, decision log, R2 snapshot |
| `bling-usability-audit` | UI testing and visual polish | YoBrowser-driven BLING usability audits |
| `kaizen-autonomous-update` | Autonomous system improvement | Full system-wide Kaizen update cycle |

Skills are installed at `%APPDATA%\DeepChat\skills\<name>\SKILL.md`. They load on demand via `skill_view()` and unload after use.

## Deployment Pipeline

**`tools/deploy.py`** is the automated deployment pipeline. It syncs canonical files to the DeepChat runtime:

```bash
python tools/deploy.py              # Deploy everything
python tools/deploy.py --dry-run    # Preview what would change
python tools/deploy.py --skills-only  # Deploy only skills
```

**What it deploys:**

| Asset | Canonical Path | Runtime Target |
|:------|:---------------|:---------------|
| System prompts | `DEFAULT.md`, `META-PROMPT-DEEPSEEK.md`, `QWAV-DEFAULT.md` | `agent.db` (SQLite) |
| Skills | `skills/<name>/SKILL.md` | `%APPDATA%\DeepChat\skills\<name>\SKILL.md` |
| Config files | `config/mcp-settings.json`, `config/acp_agents.json` | `%APPDATA%\DeepChat\` |
| Default system prompt | Managed in `app-settings.json` | `%APPDATA%\DeepChat\app-settings.json` |

**Post-deployment:** DeepChat restart required for prompt and skill changes. Templates activate immediately.

### Three-Way Redundancy

Designed to survive platform failure (GitHub org flag, Google account issue, etc.):

| Layer | Mechanism | Failure Mode It Survives |
|:------|:----------|:-------------------------|
| 1. GitHub | `git push origin main` on every commit | Local disk failure |
| 2. Google Drive | Canonical files live on Google Drive | GitHub outage / org flag |
| 3. Cloudflare R2 | Sync via `cloudflare-deployer` skill | Google account issue |

### Consolidation Note (2026-05-27)

**`optimized-settings/` has been ELIMINATED.** It was a deployment staging mirror that forked from canonical source, causing confusion and divergence. All unique assets (9 skills, 3 config files) were consolidated into canonical root paths. The `.gitignore` blocks its return.

## File Structure

```
G:\My Drive\prompts\              # CANONICAL SOURCE (git-tracked, on Google Drive)
+-- DEFAULT.md                    # Projects agent system prompt (v3.9, ~41K)
+-- META-PROMPT-DEEPSEEK.md       # Prompts agent system prompt (v5.0, ~54K)
+-- QWAV-DEFAULT.md               # QWAV agent system prompt (v3.8, ~40K)
+-- prompts.json                  # Auto-generated template registry
+-- HANDOFF.md                    # Agent handoff protocol
+-- README.md                     # Repository documentation
+-- LICENSE                       # License file
+-- agents/
|   +-- PROJECTS-AGENT.md         # Deployment config for Projects
|   +-- PROMPTS-AGENT.md          # Deployment config for Prompts
|   +-- QWAV-AGENT.md             # Deployment config for QWAV
|   +-- SUBAGENT-REFERENCE.md     # Parent-facing subagent reference
|   +-- SYSTEM-PROMPT-SIZING.md   # Sizing guide
|   +-- subagents/
|       +-- EXPLORER-SUBAGENT.md
|       +-- IMPLEMENTER-SUBAGENT.md
|       +-- REVIEWER-SUBAGENT.md
+-- skills/                       # 9 on-demand workflow skills (canonical source)
|   +-- bling-usability-audit/
|   +-- closeout-manager/
|   +-- cloudflare-deployer/
|   +-- email-composer/
|   +-- git-hygiene/
|   +-- github-manager/
|   +-- kaizen-autonomous-update/
|   +-- publication-publisher/
|   +-- template-catalog/
+-- config/                       # DeepChat runtime config files
|   +-- mcp-settings.json
|   +-- acp_agents.json
|   +-- model-config.json
+-- templates/                    # 18 fill_prompt_template templates
+-- tools/
|   +-- deploy.py                 # Automated deployment pipeline
|   +-- system_audit.py           # System health check utility
|   +-- kaizen_engine.py          # Kaizen self-improvement engine
|   +-- rebuild_prompts_json.py   # Template registry builder
+-- discovery/                    # Discovery Index infrastructure
+-- audit/                        # System audit reports
+-- email/                        # Email agent templates
+-- .github/                      # GitHub workflows
+-- .wrangler/                    # Wrangler state
```
