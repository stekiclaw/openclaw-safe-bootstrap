# Workspace After Bootstrap

This is what your workspace should look like after a successful bootstrap.

## Directory tree

```
~/.openclaw/workspace/
├── AGENTS.md                              # Roles, verification gates, multi-agent contracts
├── TOOLS.md                               # Shell boundaries, operational guardrails
├── SOUL.md                                # Tone and expression
├── MEMORY.md                              # Long-term memory with rules
├── USER.md                                # About the human (fill in manually)
│
├── memory/
│   ├── YYYY-MM-DD.md                      # Raw daily notes
│   ├── candidates/                        # Pending memory candidates
│   │   └── memory_candidates_YYYYMMDD.md
│   └── candidate-reviews/                 # Reviewed candidates
│
├── prompts/
│   ├── verifier_prompt.md                 # Falsification-first verification
│   ├── compact_no_tools_prompt.md         # Tool-free compaction
│   ├── subagent_briefing_template.md      # Structured delegation
│   ├── multi_agent_contracts.md           # Communication contracts
│   ├── skill_blocking_call_rule.md        # Skill-match discipline
│   └── safe_api_over_shell.md             # Native API preference
│
├── inventories/
│   ├── capability_inventory.md            # All capabilities + trust levels
│   ├── dangerous_surfaces.md              # High-trust surfaces + mitigations
│   └── prompt_precedence.md               # Prompt assembly documentation
│
├── playbooks/
│   ├── verifier_playbook.md               # When/how to verify
│   ├── retry_discipline_playbook.md       # Diagnose before retry
│   ├── memory_candidate_workflow.md       # Visible memory candidates
│   └── worktree_isolation_playbook.md     # When to isolate
│
├── scripts/
│   ├── route-verifier.sh                  # Verifier routing decision
│   ├── auto-insert-verifier.sh            # Gated verifier insertion
│   ├── generate-memory-candidates.sh      # Draft candidates
│   ├── review-memory-candidate.sh         # Review candidates
│   ├── self-repair-helper.sh              # Failure diagnosis
│   ├── decide-isolation.sh                # Isolation decision
│   ├── run-compact-flow.sh                # Manual compact
│   ├── show-operator-summary.sh           # Boundary summary
│   └── show-surface-alignment.sh          # Surface coverage
│
├── backups/
│   └── self-opt-YYYYMMDD-HHMMSS/          # Pre-change snapshots
│
├── reports/
│   └── bootstrap_result_report.md         # Completion report
│
└── skills/
    └── openclaw-safe-bootstrap/           # This skill (self-reference)
```

## What you should do after bootstrap

1. **Fill in `USER.md`** — The agent needs to know who it's helping
2. **Customize `SOUL.md`** — Give it your preferred personality
3. **Review `AGENTS.md`** — Adjust role contracts if needed
4. **Check the report** — Read `reports/bootstrap_result_report.md` for any PARTIAL items
5. **Start using it** — The governance is live, just work normally
