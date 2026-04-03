---
name: openclaw-safe-bootstrap
description: Bootstrap a fresh OpenClaw environment to production-grade governance in one pass. Use when setting up a new OpenClaw instance, hardening an existing one, or reproducing the safe capability bundle (verifier workflow, completion gates, memory discipline, dangerous-surface inventory, retry discipline, multi-agent contracts, compact flow, operator summary) on any OpenClaw host. NOT for runtime expansion, daemon creation, cross-session IPC, prompt-shell bridging, or relaxing MCP/plugin trust.
---

# OpenClaw Safe Bootstrap

Turn a fresh OpenClaw install into a governed, verification-first environment.

## When to use

- New OpenClaw instance needs governance from day one.
- Existing instance needs the safe capability bundle added or audited.
- Reproducing the hardened setup on another machine.

## Forbidden actions

Do not implement any of these during bootstrap:

- default-on background Auto-Dream durable writes
- daemon / supervisor behavior
- cross-session IPC expansion
- browser / computer-use deep integration
- prompt-shell bridge
- default-relaxed MCP or plugin trust
- silent long-term memory writes

## Execution workflow

Every phase follows the same loop:

1. **Audit** current state.
2. **Plan** changes (write a short plan before touching files).
3. **Backup** affected files.
4. **Implement** the smallest safe change set.
5. **Validate** with real checks (run scripts, read files, verify content).
6. **Report** with explicit PASS / PARTIAL / FAIL verdict and rollback path.

## Phases

Run phases in order. Do not skip ahead.

### Phase 0 — Baseline governance

Create or verify these workspace files:

| File | Purpose |
|---|---|
| `AGENTS.md` | Roles, parallelism rules, verification gates |
| `TOOLS.md` | Tool boundaries, shell discipline, operational guardrails |
| `SOUL.md` | Tone and expression only — no security boundaries here |
| `MEMORY.md` | Long-term memory with retention/exclusion rules |

Also establish:
- `backups/` directory with timestamped snapshots before each phase.
- Report output path (default: `reports/` in workspace).

Read `references/governance-templates.md` for recommended content.

### Phase 1 — Prompt library and capability inventory

Create the local prompt library under `prompts/`:

| File | When to load |
|---|---|
| `verifier_prompt.md` | Before any verifier subagent task |
| `compact_no_tools_prompt.md` | During compact / summarize tasks |
| `subagent_briefing_template.md` | When delegating to any subagent |
| `multi_agent_contracts.md` | When running multi-agent workflows |
| `skill_blocking_call_rule.md` | Included in AGENTS.md behavioral rules |
| `safe_api_over_shell.md` | Included in TOOLS.md shell discipline |

Create capability inventories under `inventories/`:

| File | Purpose |
|---|---|
| `capability_inventory.md` | All current capabilities and their trust level |
| `dangerous_surfaces.md` | High-trust surfaces with mitigations |
| `prompt_precedence.md` | Prompt assembly order and static/dynamic boundaries |

Read `references/prompt-library.md` for the actual prompt content to install.

### Phase 2 — Verification and discipline workflows

Create playbooks under `playbooks/`:

| File | Purpose |
|---|---|
| `verifier_playbook.md` | How and when to invoke the verifier |
| `retry_discipline_playbook.md` | Diagnose-before-retry rules |
| `memory_candidate_workflow.md` | Visible memory candidate generation |
| `worktree_isolation_playbook.md` | When to isolate work |

Create helper scripts under `scripts/`:

| Script | Purpose |
|---|---|
| `route-verifier.sh` | Decide if a task needs verifier routing |
| `auto-insert-verifier.sh` | Visible gated verifier insertion |
| `generate-memory-candidates.sh` | Draft memory candidates without silent writes |
| `review-memory-candidate.sh` | Review and approve memory candidates |
| `self-repair-helper.sh` | Diagnose and suggest fixes for common failures |
| `decide-isolation.sh` | Decide if worktree isolation is worth it |
| `run-compact-flow.sh` | Manual compact flow |
| `show-operator-summary.sh` | Unified operator boundary summary |
| `show-surface-alignment.sh` | Dangerous surface alignment check |

Read `references/scripts-source.md` for script implementations.

### Phase 3 — Multi-agent role contracts

Add to `AGENTS.md`:

- **Coordinator/Main**: owns user request, inspects evidence before synthesis
- **Researcher**: gather evidence, read-only
- **Implementer**: smallest correct change
- **Verifier**: try to falsify, verdict required
- **Notifier**: communicate status only when needed

Include:
- Safe vs unsafe parallelism rules
- Subagent briefing requirements (use template)
- Explicit message communication contracts
- Completion gate: verifier must run before declaring non-trivial work done

Read `references/multi-agent-contracts.md` for role definitions.

### Phase 4 — Memory and compact discipline

Set up the memory structure:

```
memory/
├── YYYY-MM-DD.md          # raw daily notes
├── candidates/            # pending memory candidates
└── candidate-reviews/     # reviewed candidates
```

Rules to encode:
- Raw daily notes: anything relevant, low bar.
- Candidates: generated visibly, never silently promoted.
- Long-term MEMORY.md: only stable, non-sensitive, reviewed entries.
- Compact tasks: pure text, no tool calls, use `compact_no_tools_prompt.md`.
- Never retain secrets, tokens, or hidden reasoning traces.

### Phase 5 — Validation and report

After all phases:

1. Run `scripts/show-operator-summary.sh` to verify boundary posture.
2. Run `scripts/show-surface-alignment.sh` to verify dangerous surface coverage.
3. Confirm all files exist and are non-empty.
4. Write a completion report with:
   - Per-phase status (PASS / PARTIAL / FAIL)
   - Files created/modified
   - Rollback path
   - Any deferred items with clear rationale

## What this skill does NOT do

- Modify `openclaw.json` or gateway config
- Change runtime permissions or sandbox settings
- Enable new plugins or MCP servers
- Create background daemons or scheduled tasks
- Expand shell or elevated access

## Acceptance standard

A feature is complete only when:
- It has real effect validation (not just "file exists")
- It has explicit PASS / PARTIAL / FAIL reasoning
- It has a rollback path documented
- It does not inflate capability beyond declared safe boundary
