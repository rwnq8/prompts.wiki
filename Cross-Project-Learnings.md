# Cross-Project Learnings

**Last updated:** 2026-05-27 | **Lessons:** L1-L66

> **Purpose:** Catalog of systemic failures, edge cases, and recovery patterns discovered across all projects. Each lesson includes the symptom, root cause, fix, and prevention. These lessons inform system prompt design and template updates.

---

## Git & Filesystem

### L1: Filesystem verification after writes
**Symptom:** Agent claims file written, but file doesn't exist on disk.
**Root Cause:** Tool success message treated as verification without `Test-Path` check.
**Fix:** After every write/edit: `Test-Path <file>` AND `Get-Content <file> -First 5`.
**Prevention:** Embedded in all generated prompts via §9.11 Task Execution Audit.

### L13: Git log verification after commits
**Symptom:** Agent claims commit made, but `git log` shows no commit.
**Root Cause:** Commit command failed silently; agent assumed success.
**Fix:** After every commit: `git log -1 --oneline` to verify.
**Prevention:** Structural enforcement in all Git Protocol sections.

### L14: Never use -ErrorAction SilentlyContinue
**Symptom:** Silent failures masked by suppressed error output.
**Root Cause:** PowerShell's `-ErrorAction SilentlyContinue` hides path-not-found, permissions, encoding errors.
**Fix:** Use `Test-Path` for existence checks; `-ErrorAction Stop` with try/catch otherwise.
**Prevention:** PowerShell Error Handling Protocol in every generated prompt.

### L15: Tool success ≠ filesystem truth
**Symptom:** Tool reports success but file is corrupt, partial, or missing.
**Root Cause:** Trusting tool output without filesystem audit.
**Fix:** Always `Test-Path` + `Get-Content -First 5` after writes.
**Prevention:** Embedded in all write workflows.

### L18: Never trust tool success messages
**Symptom:** Same as L15 — tool API says "written" but file is empty or missing.
**Root Cause:** Write tool returns success before OS flush completes.
**Fix:** Mandatory filesystem verification after every write.
**Prevention:** Combined with L15 in structural audit gates.

### L19: Branch rename by parallel process
**Symptom:** Agent creates feature branch, parallel process renames it, agent continues under old name.
**Root Cause:** Git operations from multiple sessions/processes on same repo.
**Fix:** Before every commit, compare current branch name against session-start recorded name. If branch name changed but commits are same, update recorded name — do NOT create another branch.
**Prevention:** Added to §7.1 Compiler-Level Requirements — pre-work branch check with rename detection.
**Discovered:** 2026-05-27 during agent-subagent-refactoring session.

### L20: Never reuse a branch across projects
**Symptom:** Branch created for Project A gets reused for Project B, mixing commits.
**Root Cause:** Branch naming not project-scoped.
**Fix:** Create fresh `feature/` branch per project session. Never reuse.
**Prevention:** Branch naming convention enforces unique feature branches.

### L21: Stale references after file deletion
**Symptom:** Documentation references deleted files.
**Root Cause:** File deleted but cross-references in Tier 1-3 docs not updated.
**Fix:** Audit ALL documentation files for stale references when files are deleted.
**Prevention:** Mandatory cross-reference audit on file deletion.

---

## Subagent & Delegation

### L39: Subagent output truncation at ~32K tokens
**Symptom:** Subagent output cuts off mid-sentence.
**Root Cause:** Subagent response budget is ~32K tokens; long-form generation exceeds it.
**Fix:** Break long-form generation into sections using chain mode. Parent assembles results.
**Prevention:** Subagent task prompts must include token budget awareness.

### L40: Batch write failures after 4+ successful writes
**Symptom:** First 3-4 writes succeed, subsequent writes silently fail.
**Root Cause:** Tool session buffer exhaustion or rate limiting.
**Fix:** After 4 writes, verify aggressively. Fall back to Python `open()` + `write()` for batch operations.
**Prevention:** Never trust a sequence of 4+ successful writes without verification.

---

## Prompt Engineering

### L16: Temperature=0 is NOT a fabrication guard
**Symptom:** Agents operating at temperature 0.0 still hallucinate.
**Root Cause:** Deterministic decoding doesn't prevent training-data confabulation.
**Fix:** Structural defenses (git log verification, filesystem audit, Python re-execution) are the real guard.
**Prevention:** Embedded in system prompt generator's guardrails section.

### L17: Audit filesystem, not memory
**Symptom:** Agent references file state from memory that no longer matches disk.
**Root Cause:** Agent's context window contains stale state.
**Fix:** Always re-read from disk before acting on file state.
**Prevention:** Filesystem-audit-before-action pattern in all workflows.

### L22-L23: Shared name ≠ shared structure
**Symptom:** Two documents both reference "phase gates" but define them differently.
**Root Cause:** Convergence assumed from vocabulary overlap without structure audit.
**Fix:** Before claiming convergence, audit source documents for the claimed vocabulary.
**Prevention:** Structural audit gate before claiming alignment.

### L25: Frame around ideas, not identities
**Symptom:** Prompts become identity-centric ("You are an X agent") rather than task-centric.
**Root Cause:** Identity framing encourages role-playing over task execution.
**Fix:** Frame prompts around the work to be done, not the agent's persona.
**Prevention:** "What this agent does" not "who this agent is."

### L26-L28: Mandatory reader testing
**Symptom:** Generated documents pass internal validation but confuse external readers.
**Root Cause:** No blind reader testing — author validates own output.
**Fix:** Every document-generation prompt must include mandatory reader testing protocols.
**Prevention:** REVIEWER subagent with Type A (Blind Validation) and Type B (Fabrication Audit) modes.

---

## Python & Execution

### L38: Never use null bytes as in-band markers
**Symptom:** Python scripts using `\x00` as delimiters crash on Windows.
**Root Cause:** Windows text handling truncates at null bytes.
**Fix:** Use printable delimiters (e.g., `__SPLIT__`) instead.
**Prevention:** Cross-platform delimiter policy in Python scripts.

---

## Deployment & Settings

### §0.6: Autonomous settings deployment
**Lesson:** Agents can and should deploy their own prompt/skill/settings changes to the DeepChat runtime.
**Mechanism:** Direct `agent.db` SQLite writes + `app-settings.json` edits + skill file copies.
**Caveat:** DeepChat restart required for changes to take effect. Templates activate immediately.

---

## Anti-Patterns Catalog

| Anti-Pattern | Lesson | Fix |
|:-------------|:-------|:----|
| "I will commit..." without executing | General | Rule 14: No Claim Without Execution Evidence |
| `python -c "..."` from PowerShell | Rule 13 | Write to temp file, execute file |
| Unicode in console output | Rule 12 | Pre-execution Unicode safety scan |
| Planning spiral (read-only loop) | Mid-Session Checkpoint | Force execution when (planned > 0) AND (reads >= 2) |
| Assuming subagents have file I/O | ~35% reliability | All inputs inline; parent handles all I/O |
| Branch on main/master | Git Protocol | Feature branches only |
| Deleting PERMANENT files | File Lifecycle | NEVER delete versioned content or mandatory docs |

---

*Lessons L1-L66 catalogued. New lessons added as they're discovered across all projects.*
