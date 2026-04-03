# Phase Details

Detailed breakdown of each bootstrap phase.

## Phase 0 — Baseline Governance

**Goal:** Establish the foundational workspace files that define how the agent operates.

**Creates:**
- `AGENTS.md` — Roles, verification gates, parallelism rules, retry discipline
- `TOOLS.md` — Shell boundaries, operational guardrails, tool preferences
- `SOUL.md` — Tone and expression (no security boundaries here)
- `MEMORY.md` — Long-term memory with retention/exclusion rules
- `backups/` — Directory for pre-change snapshots
- `reports/` — Directory for phase completion reports

**Templates:** See `skill/references/governance-templates.md`

**Validation:** All files exist and contain the expected sections.

---

## Phase 1 — Prompt Library & Capability Inventory

**Goal:** Deploy reusable prompt templates and document current capabilities.

**Creates under `prompts/`:**
| File | Purpose |
|---|---|
| `verifier_prompt.md` | Falsification-first verification |
| `compact_no_tools_prompt.md` | Tool-free compaction discipline |
| `subagent_briefing_template.md` | Structured subagent delegation |
| `multi_agent_contracts.md` | Communication and role contracts |
| `skill_blocking_call_rule.md` | Skill-match-then-call discipline |
| `safe_api_over_shell.md` | Native API preference over shell |

**Creates under `inventories/`:**
| File | Purpose |
|---|---|
| `capability_inventory.md` | All capabilities with trust levels |
| `dangerous_surfaces.md` | High-trust surfaces with mitigations |
| `prompt_precedence.md` | Prompt assembly order documentation |

**Content source:** `skill/references/prompt-library.md`

**Validation:** All files present and non-empty.

---

## Phase 2 — Verification & Discipline Workflows

**Goal:** Make verification, retry discipline, and memory management actionable workflows.

**Creates under `playbooks/`:**
| File | Purpose |
|---|---|
| `verifier_playbook.md` | When and how to invoke verification |
| `retry_discipline_playbook.md` | Diagnose-before-retry rules |
| `memory_candidate_workflow.md` | Visible memory candidate flow |
| `worktree_isolation_playbook.md` | When to use isolation |

**Creates under `scripts/`:**
| Script | Purpose |
|---|---|
| `route-verifier.sh` | Decide if task needs verifier |
| `auto-insert-verifier.sh` | Gated verifier insertion |
| `generate-memory-candidates.sh` | Draft candidates visibly |
| `review-memory-candidate.sh` | Review pending candidates |
| `self-repair-helper.sh` | Diagnose common failures |
| `decide-isolation.sh` | Decide if isolation is needed |
| `run-compact-flow.sh` | Manual compact entry point |
| `show-operator-summary.sh` | Boundary summary |
| `show-surface-alignment.sh` | Surface coverage check |

**Script source:** `skill/references/scripts-source.md`

**Validation:** Scripts are executable and produce expected output.

---

## Phase 3 — Multi-Agent Role Contracts

**Goal:** Prevent multi-agent chaos by defining clear roles and rules.

**Updates `AGENTS.md` with:**
- Five role definitions (Coordinator, Researcher, Implementer, Verifier, Notifier)
- Safe vs unsafe parallelism rules
- Subagent briefing requirements
- Completion gate (verifier before declaring done)

**Reference:** `skill/references/multi-agent-contracts.md`

**Validation:** AGENTS.md contains all role definitions and parallelism rules.

---

## Phase 4 — Memory & Compact Discipline

**Goal:** Establish memory structure that's visible and never writes silently.

**Creates:**
```
memory/
├── YYYY-MM-DD.md          # Raw daily notes (low bar)
├── candidates/            # Pending memory candidates
└── candidate-reviews/     # Reviewed candidates
```

**Encodes rules:**
- Candidates are generated visibly, never silently promoted
- Long-term memory: only stable, non-sensitive, reviewed entries
- Compact tasks: pure text, no tool calls
- Never retain secrets, tokens, or hidden reasoning traces

**Validation:** Directory structure exists, rules documented in MEMORY.md.

---

## Phase 5 — Validation & Report

**Goal:** Prove everything works and document the result.

**Steps:**
1. Run `show-operator-summary.sh` — verify boundary posture
2. Run `show-surface-alignment.sh` — verify surface coverage
3. Confirm all files exist and are non-empty
4. Write completion report with:
   - Per-phase PASS / PARTIAL / FAIL
   - All files created/modified
   - Rollback path
   - Deferred items with rationale

**Acceptance:** Every feature has real validation, explicit verdict, and rollback path.
