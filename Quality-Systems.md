# ✅ Quality Systems

OpenClaw Swarm has two overlapping quality control systems that work together to ensure agents produce correct, tested, and complete work.

---

## Overview

```
Agent completes task
         │
         ▼
┌─────────────────────┐
│  Agent-as-Judge      │  ← LLM HARVEST: "Did the agent do the job?"
│  (brain.py)          │
└────────┬────────────┘
         │ verdict: "completed"
         ▼
┌─────────────────────┐
│  Self-Reflection     │  ← Parse agent's own ```verdict``` block
│  Gate (workers.py)   │
└────────┬────────────┘
         │
    ┌────┴────┐
    │         │
  PASS      FAIL
    │         │
    ▼         ▼
completed   record failure
    │         → requeue or triage
    ▼
DECOMPOSE
follow-ups
```

Both systems must agree for a task to be marked complete.

---

## System 1: Agent-as-Judge (LLM HARVEST)

**Location:** `engine.py` → `_harvest_and_gate()`
**Decision maker:** LLM Brain (`brain.consult(Situation.HARVEST)`)

### How It Works

When the engine detects that an agent has gone idle but its task is still marked `running`:

1. The engine gathers evidence:
   - Does a report file exist for this task?
   - What does the agent's recent session output say?
   - What were the task spec and acceptance criteria?

2. The LLM brain acts as an **independent judge**:
   - Reviews the agent's session tail (~3000 chars)
   - Checks against the original spec and acceptance criteria
   - Returns a verdict: `completed`, `failed`, `working`, or `unknown`

### What the Judge Catches

| Issue | Detection Method |
|-------|-----------------|
| **Wrong task executed** | Session output doesn't match task spec |
| **Hallucinated completion** | Claims done but no evidence in session |
| **Ignored assignment** | Agent worked on something entirely different |
| **Partial completion** | Some work done but acceptance criteria not met |
| **Still working** | Agent is mid-task (not actually idle) |

### Example Judgment

```json
{
  "verdict": "failed",
  "reason": "Agent worked on T022 (UI components) instead of assigned T015 (API caching)",
  "summary": "The session shows the agent focused on frontend work. No evidence of caching implementation."
}
```

### Fallback

If the LLM is unavailable, the harvest returns `{verdict: "unknown"}`. The engine then falls back to checking if a report file exists — if it does, it trusts the report.

---

## System 2: Self-Reflection Gate

**Location:** `workers.py` → `parse_verdict()`
**Decision maker:** The agent itself (structured self-assessment)

### How It Works

Every task message sent to agents includes this instruction:

```
SELF-REFLECTION (REQUIRED):
At the END of your report, include:

```verdict
{"verdict": "pass" or "fail", "confidence": 0.0-1.0, "tests_ran": true/false,
 "tests_passed": N, "tests_failed": N, "risks": ["..."],
 "summary": "1-2 sentence self-assessment"}
```
```

The engine parses this structured block from the agent's report file.

### Gate Logic

```python
agent_pass = verdict.get("verdict") == "pass"
confidence = verdict.get("confidence", 0.5)
passed = agent_pass AND confidence >= 0.6
```

A task passes the gate only if:
1. The agent self-assessed as `"pass"`
2. The confidence is ≥ 0.6 (60%)

### Verdict Fields

| Field | Type | Description |
|-------|------|-------------|
| `verdict` | `"pass"` or `"fail"` | Agent's self-assessment |
| `confidence` | 0.0 - 1.0 | How confident the agent is |
| `tests_ran` | bool | Whether tests were executed |
| `tests_passed` | int | Number of passing tests |
| `tests_failed` | int | Number of failing tests |
| `risks` | list[str] | Known risks or caveats |
| `summary` | string | 1-2 sentence self-assessment |

### Example Verdict

```json
{
  "verdict": "pass",
  "confidence": 0.85,
  "tests_ran": true,
  "tests_passed": 12,
  "tests_failed": 0,
  "risks": ["No integration tests for Redis connection failures"],
  "summary": "Implemented caching layer with TTL support. All 12 unit tests pass. Redis connection pooling added."
}
```

### Fallback Parsing

If no `` ```verdict``` `` block is found, the gate falls back to heuristics:

1. **Status line detection** — looks for `**Status: ✅ Complete**` or similar in the report
2. **Report exists** — if a report file exists and has content, assumes pass (legacy mode)

### Gate Result Structure

```python
{
    "passed": True,           # Overall pass/fail
    "verdict": {...},         # Parsed JSON (or None)
    "summary": "...",         # Human-readable summary
    "source": "self-reflection",  # or "heuristic" or "legacy"
    "confidence": 0.85        # Agent's confidence
}
```

---

## How They Work Together

### Happy Path

```
1. Agent finishes task, writes report with ```verdict``` block
2. LLM HARVEST: verdict="completed" ✓
3. Self-reflection gate: agent said "pass" with 0.85 confidence ✓
4. Task marked DONE, moved to completed[]
5. LLM DECOMPOSE generates follow-up tasks
```

### Caught by Judge

```
1. Agent drifted off-task, wrote report about wrong work
2. LLM HARVEST: verdict="failed" — agent worked on wrong task ✗
3. Gate never runs (judge caught it first)
4. Failure recorded, task requeued
```

### Caught by Gate

```
1. Agent attempted task but couldn't get tests passing
2. LLM HARVEST: verdict="completed" (sees activity in session) ✓
3. Self-reflection gate: agent said "fail" with 0.3 confidence ✗
4. Failure recorded with gate summary
5. If retry_count >= max_retries → LLM TRIAGE
```

### Both Catch It

```
1. Agent produced broken output
2. LLM HARVEST: verdict="failed" ✗
3. Failure recorded immediately (gate not needed)
4. Task requeued or triaged
```

---

## Failure Tracking

Every failure is recorded as a `FailureRecord`:

```python
class FailureRecord(BaseModel):
    attempt: int      # Which attempt (1, 2, 3...)
    reason: str       # Why it failed
    summary: str      # Detailed summary
    agent: str        # Which agent was assigned
    timestamp: str    # When it failed
    source: str       # "harvest", "gate", or "stale"
```

Failures are stored on the task (not in the spec) to keep specs clean. The triage LLM sees the full failure history.

### Failure Sources

| Source | Meaning |
|--------|---------|
| `harvest` | LLM judge said task failed |
| `gate` | Self-reflection gate rejected (low confidence or agent said "fail") |
| `stale` | Agent was idle while task marked running (repeatedly) |

---

## Triage Escalation

When `task.retry_count >= engine.max_retries` (default 3), the engine escalates to LLM TRIAGE:

```
Failure recorded
    │
    ├── retry_count < max_retries
    │   └── Requeue (ready state, try again)
    │
    └── retry_count >= max_retries
        └── LLM TRIAGE decision:
            ├── SHELVE — give up on this task
            ├── REWRITE — fix the spec
            ├── REASSIGN — try different agent
            └── SPLIT — break into smaller tasks
```

See [[Brain and LLM]] for TRIAGE details.

---

## Monitoring Quality

### Dashboard

- **Tasks page** — shows failure count per task, gate results in task modal
- **Brain page** — shows all HARVEST calls with verdicts
- **Events page** — `task_failed`, `completed`, `requeued` events

### Events

```bash
# Check gate results in events
grep "completed" events.jsonl | jq '.gate'

# Check failures
grep "task_failed" events.jsonl | jq '{task_id, reason, source}'
```

### Key Metrics

| Metric | Healthy | Warning |
|--------|---------|---------|
| Gate pass rate | > 80% | < 60% |
| Avg confidence | > 0.7 | < 0.5 |
| Triage rate | < 10% of tasks | > 25% |
| Stale detection | Rare | Frequent (check agent_timeout) |
