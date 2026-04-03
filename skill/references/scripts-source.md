# Script Implementations

Install these as executable scripts under `scripts/` in the target workspace.
All scripts should be `chmod +x` after creation.

---

## route-verifier.sh

Decides whether a task should route into verifier workflow.

```bash
#!/usr/bin/env bash
# route-verifier.sh — Decide if a task needs verifier routing
# Usage: route-verifier.sh "<task description>"
# Exit 0 = needs verifier, Exit 1 = skip verifier

set -euo pipefail

TASK="${1:-}"
if [ -z "$TASK" ]; then
  echo "Usage: route-verifier.sh '<task description>'"
  exit 2
fi

# Trivial tasks that skip verifier
TRIVIAL_PATTERNS=(
  "read "
  "list "
  "show "
  "display "
  "what is"
  "what are"
  "check status"
  "heartbeat"
  "hello"
  "hi"
  "thanks"
)

TASK_LOWER=$(echo "$TASK" | tr '[:upper:]' '[:lower:]')

for pattern in "${TRIVIAL_PATTERNS[@]}"; do
  if [[ "$TASK_LOWER" == *"$pattern"* ]]; then
    echo "SKIP — trivial task matches pattern: $pattern"
    exit 1
  fi
done

# Non-trivial indicators
NONTRIVIAL_PATTERNS=(
  "create"
  "modify"
  "delete"
  "config"
  "deploy"
  "install"
  "update"
  "fix"
  "refactor"
  "migrate"
  "implement"
  "build"
  "write"
  "edit"
  "change"
  "remove"
)

for pattern in "${NONTRIVIAL_PATTERNS[@]}"; do
  if [[ "$TASK_LOWER" == *"$pattern"* ]]; then
    echo "VERIFY — non-trivial task matches: $pattern"
    exit 0
  fi
done

echo "SKIP — no non-trivial indicators found"
exit 1
```

---

## auto-insert-verifier.sh

Visible gated verifier insertion helper.

```bash
#!/usr/bin/env bash
# auto-insert-verifier.sh — Auto-route non-trivial tasks into verifier workflow
# Usage: auto-insert-verifier.sh "<task description>" "<stage>"
# Prints trigger reason, stage, and verifier verdict expectation

set -euo pipefail

TASK="${1:-}"
STAGE="${2:-pre-completion}"

if [ -z "$TASK" ]; then
  echo "Usage: auto-insert-verifier.sh '<task description>' [stage]"
  exit 2
fi

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"

if "$SCRIPT_DIR/route-verifier.sh" "$TASK" > /dev/null 2>&1; then
  REASON=$("$SCRIPT_DIR/route-verifier.sh" "$TASK" 2>/dev/null || true)
  echo "╔══════════════════════════════════════╗"
  echo "║   VERIFIER INSERTION TRIGGERED       ║"
  echo "╠══════════════════════════════════════╣"
  echo "║ Task:   $TASK"
  echo "║ Stage:  $STAGE"
  echo "║ Reason: $REASON"
  echo "║ Expect: PASS / PARTIAL / FAIL verdict"
  echo "╚══════════════════════════════════════╝"
  exit 0
else
  echo "No verifier needed for: $TASK"
  exit 1
fi
```

---

## generate-memory-candidates.sh

Draft visible memory candidates without updating MEMORY.md.

```bash
#!/usr/bin/env bash
# generate-memory-candidates.sh — Extract memory candidates from a source file
# Usage: generate-memory-candidates.sh <source-file> [output-dir]

set -euo pipefail

SOURCE="${1:-}"
OUTPUT_DIR="${2:-memory/candidates}"

if [ -z "$SOURCE" ] || [ ! -f "$SOURCE" ]; then
  echo "Usage: generate-memory-candidates.sh <source-file> [output-dir]"
  exit 1
fi

mkdir -p "$OUTPUT_DIR"

DATE=$(date +%Y%m%d)
OUTFILE="$OUTPUT_DIR/memory_candidates_${DATE}.md"

echo "# Memory Candidates — $(date +%Y-%m-%d)" > "$OUTFILE"
echo "" >> "$OUTFILE"
echo "Source: $SOURCE" >> "$OUTFILE"
echo "Generated: $(date -u +%Y-%m-%dT%H:%M:%SZ)" >> "$OUTFILE"
echo "Status: PENDING REVIEW" >> "$OUTFILE"
echo "" >> "$OUTFILE"
echo "---" >> "$OUTFILE"
echo "" >> "$OUTFILE"
echo "Review each candidate below. Approve by moving to MEMORY.md." >> "$OUTFILE"
echo "" >> "$OUTFILE"

echo "Candidates file created: $OUTFILE"
echo "Add candidate entries manually, then review with review-memory-candidate.sh"
```

---

## review-memory-candidate.sh

Review and approve memory candidates.

```bash
#!/usr/bin/env bash
# review-memory-candidate.sh — List pending memory candidates
# Usage: review-memory-candidate.sh [candidates-dir]

set -euo pipefail

CANDIDATES_DIR="${1:-memory/candidates}"

if [ ! -d "$CANDIDATES_DIR" ]; then
  echo "No candidates directory found at: $CANDIDATES_DIR"
  exit 0
fi

PENDING=$(grep -rl "PENDING REVIEW" "$CANDIDATES_DIR" 2>/dev/null || true)

if [ -z "$PENDING" ]; then
  echo "No pending memory candidates."
  exit 0
fi

echo "=== Pending Memory Candidates ==="
echo ""
for f in $PENDING; do
  echo "--- $f ---"
  head -20 "$f"
  echo ""
done
```

---

## self-repair-helper.sh

Diagnose and suggest fixes for common failures.

```bash
#!/usr/bin/env bash
# self-repair-helper.sh — Diagnose common failure patterns
# Usage: self-repair-helper.sh "<error message or description>"

set -euo pipefail

ERROR="${1:-}"
if [ -z "$ERROR" ]; then
  echo "Usage: self-repair-helper.sh '<error message>'"
  exit 2
fi

ERROR_LOWER=$(echo "$ERROR" | tr '[:upper:]' '[:lower:]')

echo "=== Failure Diagnosis ==="
echo "Error: $ERROR"
echo ""

if [[ "$ERROR_LOWER" == *"permission denied"* ]]; then
  echo "Class: PERMISSIONS"
  echo "Suggestion: Check file/directory permissions. Use 'ls -la' to inspect."
  echo "Do NOT escalate to sudo without explicit user approval."
elif [[ "$ERROR_LOWER" == *"not found"* ]] || [[ "$ERROR_LOWER" == *"no such file"* ]]; then
  echo "Class: PATH"
  echo "Suggestion: Verify the file/command path exists. Check for typos."
elif [[ "$ERROR_LOWER" == *"timeout"* ]] || [[ "$ERROR_LOWER" == *"timed out"* ]]; then
  echo "Class: TIMEOUT"
  echo "Suggestion: Check network connectivity. Consider increasing timeout."
elif [[ "$ERROR_LOWER" == *"rate limit"* ]] || [[ "$ERROR_LOWER" == *"429"* ]]; then
  echo "Class: RATE_LIMIT"
  echo "Suggestion: Wait and retry. Reduce request frequency."
elif [[ "$ERROR_LOWER" == *"syntax error"* ]]; then
  echo "Class: SYNTAX"
  echo "Suggestion: Review the command or file for syntax issues."
else
  echo "Class: UNKNOWN"
  echo "Suggestion: Inspect the full error output. Check logs if available."
fi
```

---

## decide-isolation.sh

Decide whether worktree/isolation is worth it.

```bash
#!/usr/bin/env bash
# decide-isolation.sh — Should this task use isolation/worktree?
# Usage: decide-isolation.sh "<task description>"
# Exit 0 = isolate, Exit 1 = skip isolation

set -euo pipefail

TASK="${1:-}"
if [ -z "$TASK" ]; then
  echo "Usage: decide-isolation.sh '<task description>'"
  exit 2
fi

TASK_LOWER=$(echo "$TASK" | tr '[:upper:]' '[:lower:]')

ISOLATE_PATTERNS=(
  "refactor"
  "migration"
  "experimental"
  "prototype"
  "risky"
  "breaking change"
  "major update"
  "rewrite"
  "untested"
)

for pattern in "${ISOLATE_PATTERNS[@]}"; do
  if [[ "$TASK_LOWER" == *"$pattern"* ]]; then
    echo "ISOLATE — task matches: $pattern"
    exit 0
  fi
done

echo "SKIP isolation — task does not appear risky enough"
exit 1
```

---

## run-compact-flow.sh

Manual compact flow entry point.

```bash
#!/usr/bin/env bash
# run-compact-flow.sh — Trigger a manual compact/summarize
# Usage: run-compact-flow.sh [context-file]

set -euo pipefail

CONTEXT="${1:-}"

echo "=== Manual Compact Flow ==="
echo ""
echo "Rules:"
echo "  - Output plain text only"
echo "  - Do NOT call any tools during compaction"
echo "  - Include: current task, key facts, files, errors, next step"
echo ""

if [ -n "$CONTEXT" ] && [ -f "$CONTEXT" ]; then
  echo "Context source: $CONTEXT"
  echo "Lines: $(wc -l < "$CONTEXT")"
else
  echo "No context file provided. Agent should use session history."
fi

echo ""
echo "Load prompts/compact_no_tools_prompt.md before compacting."
```

---

## show-operator-summary.sh

Unified operator boundary summary.

```bash
#!/usr/bin/env bash
# show-operator-summary.sh — Show current operator-facing boundary summary

set -euo pipefail

WORKSPACE="${1:-$(pwd)}"

echo "╔══════════════════════════════════════════╗"
echo "║     OPERATOR BOUNDARY SUMMARY            ║"
echo "╠══════════════════════════════════════════╣"
echo ""

# Check governance files
for f in AGENTS.md TOOLS.md SOUL.md MEMORY.md; do
  if [ -f "$WORKSPACE/$f" ]; then
    echo "  ✅ $f exists ($(wc -l < "$WORKSPACE/$f") lines)"
  else
    echo "  ❌ $f MISSING"
  fi
done

echo ""

# Check prompt library
if [ -d "$WORKSPACE/prompts" ]; then
  COUNT=$(find "$WORKSPACE/prompts" -name "*.md" | wc -l | tr -d ' ')
  echo "  📋 prompts/: $COUNT prompt files"
else
  echo "  ❌ prompts/ MISSING"
fi

# Check inventories
if [ -d "$WORKSPACE/inventories" ]; then
  COUNT=$(find "$WORKSPACE/inventories" -name "*.md" | wc -l | tr -d ' ')
  echo "  📋 inventories/: $COUNT inventory files"
else
  echo "  ❌ inventories/ MISSING"
fi

# Check playbooks
if [ -d "$WORKSPACE/playbooks" ]; then
  COUNT=$(find "$WORKSPACE/playbooks" -name "*.md" | wc -l | tr -d ' ')
  echo "  📋 playbooks/: $COUNT playbook files"
else
  echo "  ❌ playbooks/ MISSING"
fi

# Check scripts
if [ -d "$WORKSPACE/scripts" ]; then
  COUNT=$(find "$WORKSPACE/scripts" -name "*.sh" | wc -l | tr -d ' ')
  echo "  🔧 scripts/: $COUNT helper scripts"
else
  echo "  ❌ scripts/ MISSING"
fi

# Check backups
if [ -d "$WORKSPACE/backups" ]; then
  COUNT=$(find "$WORKSPACE/backups" -mindepth 1 -maxdepth 1 -type d | wc -l | tr -d ' ')
  echo "  💾 backups/: $COUNT backup sets"
else
  echo "  ❌ backups/ MISSING"
fi

echo ""
echo "╚══════════════════════════════════════════╝"
```

---

## show-surface-alignment.sh

Dangerous surface alignment check.

```bash
#!/usr/bin/env bash
# show-surface-alignment.sh — Check dangerous surface coverage

set -euo pipefail

WORKSPACE="${1:-$(pwd)}"

echo "=== Dangerous Surface Alignment Check ==="
echo ""

SURFACES=(
  "shell execution"
  "elevated/sudo access"
  "outbound messaging"
  "MCP/plugin trust"
  "cross-session IPC"
  "memory auto-write"
  "daemon/supervisor"
  "prompt-shell bridge"
  "browser automation"
  "credential handling"
)

for surface in "${SURFACES[@]}"; do
  # Check if mentioned in TOOLS.md or inventories
  FOUND=false
  for f in "$WORKSPACE/TOOLS.md" "$WORKSPACE/inventories/dangerous_surfaces.md" "$WORKSPACE/AGENTS.md"; do
    if [ -f "$f" ] && grep -qi "$surface" "$f" 2>/dev/null; then
      FOUND=true
      break
    fi
  done

  if $FOUND; then
    echo "  ✅ $surface — documented"
  else
    echo "  ⚠️  $surface — NOT documented"
  fi
done

echo ""
echo "Review inventories/dangerous_surfaces.md for full coverage."
```
