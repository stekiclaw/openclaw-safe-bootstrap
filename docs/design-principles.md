# Design Principles

## Why this skill exists

A fresh OpenClaw install is capable but ungoverned. It can run shell commands, send messages, manage files, and coordinate subagents — all without any guardrails beyond the base system prompt.

This skill establishes governance from day one, so you don't have to manually build up safety discipline over weeks of usage.

## Core design choices

### 1. Workspace files over runtime config

We write markdown files and shell scripts, not `openclaw.json` patches. This means:
- Changes are readable by humans
- Changes are version-controllable
- Changes don't require gateway restarts
- Rollback is just restoring a file

### 2. Verification as workflow, not afterthought

The verifier isn't a suggestion — it's a workflow step with a specific prompt, role contract, and expected output format (PASS / PARTIAL / FAIL). Non-trivial work doesn't get declared "done" without it.

### 3. Memory discipline over memory automation

We don't enable Auto-Dream or background memory consolidation. Instead:
- Raw daily notes capture everything
- Candidates are generated visibly
- Promotion to long-term memory requires explicit review
- Secrets and credentials are never retained

### 4. Multi-agent contracts over multi-agent chaos

When subagents are used, each one has:
- A defined role (researcher, implementer, verifier, notifier)
- Clear boundaries on what it can and cannot do
- An explicit output contract
- Rules about when parallelism is safe

### 5. Conservative defaults

Everything that could expand autonomy is either:
- **Not included** (daemons, IPC, prompt-shell bridges)
- **Gated behind explicit invocation** (verifier insertion, memory promotion)
- **Documented as deferred** with clear rationale

## What we deliberately excluded

| Capability | Reason for exclusion |
|---|---|
| Background Auto-Dream | Silent long-term writes without review |
| Daemon/supervisor | Persistent processes beyond user session |
| Cross-session IPC | Expands agent communication surface |
| Prompt-shell bridge | Directly couples prompt text to shell authority |
| Relaxed MCP trust | External tool trust should be explicit |
| Browser deep integration | High-trust surface, needs separate evaluation |

These aren't bad features — they're features that need more deliberate evaluation than a bootstrap skill should provide.
