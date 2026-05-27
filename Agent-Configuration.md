# Agent Configuration

**Last updated:** 2026-05-27 | **Source:** `G:\My Drive\prompts\agents\`

## Configuration Files

Each agent has a deployment config at `agents/<NAME>-AGENT.md` that specifies how it maps to the DeepChat runtime.

## Projects Agent

| Field | Value |
|:------|:------|
| **Agent Name** | Projects |
| **System Prompt Source** | `DEFAULT.md` (v2.0-TRIMMED, ~10K chars) |
| **Database Entry** | `agent.db` → agents table, name='Projects', agent_type='deepchat' |
| **Write Boundary** | `G:\My Drive\projects\<name>\` |
| **Primary Role** | Research, code execution, document creation — the workhorse agent |

### Tool Manifest

| Tool | Availability | Notes |
|:-----|:-------------|:------|
| Python execution | Always | Standard library only |
| File read/write/edit | Always | Within write boundary |
| Git (gh CLI) | Always | Feature branches only |
| `brave_web_search` | Always | General web search |
| `brave_local_search` | Always | Local/place search |
| YoBrowser | Always | `load_url`, `cdp_send`, `get_browser_status` |
| `fill_prompt_template` | Always | Template invocation |
| `skill_view` / `skill_list` | Always | On-demand skill loading |
| `subagent_orchestrator` | Always | EXPLORER, IMPLEMENTER, REVIEWER slots |
| `deepchat_question` | Always | User interaction |
| LinkedIn tools | Conditional | Platform-level tools |
| Buffer API | Conditional | Platform-level tools |

### Subagent Slots

| Slot ID | Role | Tool Reliability |
|:--------|:-----|:-----------------|
| `self` | EXPLORER — Divergent Thinking | ~35% file I/O |
| `slot-mp80dr5g-oh9g` | IMPLEMENTER — Convergent Execution | ~35% file I/O |
| `slot-mp80e4mj-5s1l` | REVIEWER — Critical Evaluation | ~35% file I/O |

## Prompts Agent (META-PROMPT)

| Field | Value |
|:------|:------|
| **Agent Name** | Prompts |
| **System Prompt Source** | `META-PROMPT-DEEPSEEK.md` (v4.6, ~41K chars) |
| **Database Entry** | `agent.db` → agents table, name='Prompts', agent_type='deepchat' |
| **Write Boundary** | `G:\My Drive\prompts\` (Tier-1 only) |
| **Primary Role** | System prompt factory — creates, reviews, and improves prompts for all agents |

### Tool Manifest

| Tool | Availability | Notes |
|:-----|:-------------|:------|
| Python execution | Always | Standard library only |
| File read/write/edit | Always | Within `G:\My Drive\prompts\` |
| Git (gh CLI) | Always | Feature branches only |
| `brave_web_search` | Always | General web search |
| `brave_local_search` | Always | Local/place search |
| YoBrowser | Always | Browser automation |
| `fill_prompt_template` | Always | Template creation and invocation |
| `skill_view` / `skill_list` / `skill_manage` | Always | Skill creation and loading |
| `subagent_orchestrator` | Always | EXPLORER, IMPLEMENTER, REVIEWER slots |
| `deepchat_question` | Always | User interaction |
| `get_person_profile` | Always | LinkedIn profile lookup |
| `search_people` | Always | LinkedIn people search |
| `get_company_profile` | Always | LinkedIn company lookup |
| `search_jobs` | Always | LinkedIn job search |
| Buffer API | Always | Social media management |

### Subagent Slots

| Slot ID | Role | Tool Reliability |
|:--------|:-----|:-----------------|
| `self` | EXPLORER — Divergent Thinking | ~35% file I/O |
| `slot-mp80dr5g-oh9g` | IMPLEMENTER — Convergent Execution | ~35% file I/O |
| `slot-mp80e4mj-5s1l` | REVIEWER — Critical Evaluation | ~35% file I/O |

### Scope Boundary (§0.5)

The Prompts agent has a strict scope boundary:
- **DOES:** System prompt engineering, template design, architecture updates, cross-cutting quality gates, system health
- **DOES NOT:** Execute project code, fix project-specific issues, create project deliverables, manage project backlogs, deploy to GitHub Pages

## QWAV Agent

| Field | Value |
|:------|:------|
| **Agent Name** | QWAV |
| **System Prompt Source** | `QWAV-DEFAULT.md` (v2.1, ~35K chars) |
| **Database Entry** | `agent.db` → agents table, name='QWAV', agent_type='deepchat' |
| **Write Boundary** | `G:\My Drive\QWAV\` |
| **Primary Role** | Portfolio/Program Manager — cross-project coordination, strategy, resource allocation |

### Tool Manifest

| Tool | Availability | Notes |
|:-----|:-------------|:------|
| Python execution | Always | Standard library only |
| File read/write/edit | Always | Within `G:\My Drive\QWAV\` |
| Git (gh CLI) | Always | Feature branches only |
| `brave_web_search` | Always | General web search |
| `brave_local_search` | Always | Local/place search |
| YoBrowser | Always | Browser automation |
| `fill_prompt_template` | Always | Template invocation |
| `skill_view` / `skill_list` | Always | On-demand skill loading |
| `subagent_orchestrator` | Always | EXPLORER, IMPLEMENTER, REVIEWER slots |
| `deepchat_question` | Always | User interaction |

### Subagent Slots

| Slot ID | Role | Tool Reliability |
|:--------|:-----|:-----------------|
| `self` | EXPLORER — Divergent Thinking | ~35% file I/O |
| (varies) | IMPLEMENTER — Convergent Execution | ~35% file I/O |
| (varies) | REVIEWER — Critical Evaluation | ~35% file I/O |

## Default System Prompt

| Field | Value |
|:------|:------|
| **Config Key** | `default_system_prompt` in `app-settings.json` |
| **Version** | v2.0-TRIMMED (~7.2K chars) |
| **Purpose** | Fallback prompt when no agent-specific prompt is configured |
| **Location** | `%APPDATA%\DeepChat\app-settings.json` |

## Database Schema

The `agent.db` SQLite database stores agent configurations:

```sql
-- Key columns in agents table
SELECT name, agent_type, 
       json_extract(config_json, '$.systemPrompt') as system_prompt,
       json_extract(config_json, '$.model') as model
FROM agents 
WHERE agent_type = 'deepchat';
```

### Verification Query

```python
import sqlite3
db = r'C:\Users\LENOVO\AppData\Roaming\DeepChat\app_db\agent.db'
conn = sqlite3.connect(db)
cur = conn.cursor()
cur.execute("""
    SELECT name, length(json_extract(config_json, '$.systemPrompt'))
    FROM agents WHERE agent_type='deepchat'
    AND name IN ('Projects','Prompts','QWAV')
""")
for name, length in cur.fetchall():
    print(f'{name}: {length} chars')
conn.close()
```

## Auto-Deployment Protocol (§0.6 in META-PROMPT)

The Prompts agent can autonomously deploy settings changes:

1. **System prompts:** Write to `agent.db` directly via Python + sqlite3
2. **Skills:** Copy SKILL.md to `%APPDATA%\DeepChat\skills\<name>\`
3. **App settings:** Write `default_system_prompt` to `app-settings.json`
4. **Templates:** Available immediately via `fill_prompt_template` (no restart needed for template changes)
5. **Post-deployment:** DeepChat restart required for system prompt and skill changes to take effect
