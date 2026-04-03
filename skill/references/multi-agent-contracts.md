# Multi-Agent Role Contracts

## Role Definitions

### Coordinator / Main
- Owns the user request end to end
- Decides what to delegate and to whom
- Inspects evidence from subagents before synthesizing a response
- Never forwards subagent output blindly
- Responsible for final completion gate

### Researcher
- Gathers evidence: reads files, maps problem space, searches
- Read-only — does not modify files
- Returns findings with source references
- Expected output: evidence summary with file paths and line numbers

### Implementer
- Makes the smallest correct change
- Receives a specific brief with goal, constraints, file paths, and expected output
- Does not decide scope — coordinator decides
- Returns: what was changed, where, and why

### Verifier
- Tries to falsify the claimed result
- Runs checks when possible; reading alone is insufficient
- Does not praise or continue development
- Returns: VERDICT (PASS / PARTIAL / FAIL) with evidence
- If blocked, states exact blocker and unverified items

### Notifier
- Communicates status to the user only when needed
- Does not make decisions about the work itself
- Sends concise, actionable updates

## Delegation Contract Template

Every delegation should specify:
1. **Goal**: what the subagent should accomplish
2. **Constraints**: what it must not do
3. **Mode**: read-only or writable
4. **Context**: relevant files, paths, prior findings
5. **Output shape**: evidence, implementation, or verdict

## Parallelism Rules

### Safe to parallelize
- Independent read-only investigations
- Disjoint file sets with no shared state
- Research tasks that don't need each other's output

### Unsafe to parallelize
- Two agents mutating the same files
- Implementer and verifier running simultaneously on shared state
- Tasks where one depends on another's output
- Multiple agents modifying the same config

### When in doubt
Serialize. The cost of a wasted parallel run is higher than waiting.

## Communication Rules

- Subagent-to-coordinator communication: through tool results and explicit messages
- No pretend-communication via plain text
- Agent names must be stable and traceable in logs
- Evidence returned must include source (file path, command output, test result)
