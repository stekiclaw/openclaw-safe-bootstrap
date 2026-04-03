# OpenClaw Safe Bootstrap

A portable skill that turns a fresh [OpenClaw](https://github.com/openclaw/openclaw) installation into a governed, verification-first environment — in one pass.

## What it does

Bootstraps a new OpenClaw workspace with:

- **Governance files** — AGENTS.md, TOOLS.md, SOUL.md, MEMORY.md with safe defaults
- **Prompt library** — Verifier, compact, subagent briefing, multi-agent contracts, and more
- **Capability inventories** — Dangerous surface tracking, prompt precedence, feature modes
- **Verification workflows** — Verifier routing, completion gates, retry discipline
- **Helper scripts** — 10 shell scripts for verifier routing, memory candidates, operator summaries, etc.
- **Multi-agent contracts** — Role definitions, parallelism rules, delegation templates
- **Memory discipline** — Three-layer structure (raw → candidates → curated) with visible review

## What it does NOT do

- Modify `openclaw.json` or gateway config
- Enable daemons, supervisors, or background processes
- Create cross-session IPC
- Bridge prompts to shell execution
- Relax MCP or plugin trust defaults
- Write to long-term memory silently

## Quick Start

### Install

```bash
# From .skill package
openclaw skill install openclaw-safe-bootstrap.skill

# Or copy the skill/ directory manually
cp -r skill/ ~/.openclaw/workspace/skills/openclaw-safe-bootstrap/
```

### Run

Tell your OpenClaw agent:

> 执行 openclaw-safe-bootstrap

Or paste the master prompt from [`skill/prompts/bootstrap-master-prompt.md`](skill/prompts/bootstrap-master-prompt.md).

The agent will execute 6 phases automatically:

| Phase | What happens |
|-------|-------------|
| 0 | Baseline governance files + backup setup |
| 1 | Prompt library + capability inventories |
| 2 | Verification workflows + helper scripts |
| 3 | Multi-agent role contracts |
| 4 | Memory structure + compact discipline |
| 5 | Validation + completion report |

Every phase follows: **audit → plan → backup → implement → validate → report**.

## Repository Structure

```
.
├── README.md                          # This file
├── LICENSE
├── skill/                             # Installable OpenClaw skill
│   ├── SKILL.md                       # Skill entry point
│   ├── prompts/
│   │   └── bootstrap-master-prompt.md # Ready-to-use bootstrap prompt
│   └── references/
│       ├── governance-templates.md    # AGENTS/TOOLS/SOUL/MEMORY templates
│       ├── prompt-library.md          # 6 reusable prompt templates
│       ├── multi-agent-contracts.md   # Role definitions & parallelism rules
│       └── scripts-source.md          # 10 helper script implementations
├── docs/
│   ├── design-principles.md           # Why these choices were made
│   └── phase-details.md              # Detailed phase breakdown
└── examples/
    └── workspace-after-bootstrap.md   # What a bootstrapped workspace looks like
```

## Design Principles

- **Visible over hidden** — Every change is auditable and reversible
- **Verify over trust** — Real checks, not vibes
- **Helpers over runtime changes** — Scripts and templates before deep integration
- **Explicit over automatic** — No silent writes, no default-on background processes
- **Conservative over aggressive** — Governance first, capability expansion later

## Requirements

- [OpenClaw](https://github.com/openclaw/openclaw) installed and running
- Bash shell (for helper scripts)

## License

MIT
