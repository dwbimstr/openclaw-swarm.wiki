# 🧠 Brain & LLM

The brain (`brain.py`) is the central decision engine. Every non-trivial decision in the system goes through `brain.consult()`, which:

1. Selects the prompt template for the situation
2. Fills in template variables from the current state
3. Calls the LLM (Anthropic SDK)
4. Parses JSON from the response
5. Falls back to deterministic logic if the LLM is unavailable

---

## Situations

The brain handles 6 types of decisions:

| Situation | When | Returns | Fallback |
|-----------|------|---------|----------|
| **DISPATCH** | Idle agents need tasks | `{actions: [{agent, task_id, reason}]}` | Empty actions → deterministic `find_best_task()` |
| **HARVEST** | Agent finished, judge the result | `{verdict, reason, summary}` | `"unknown"` → trust report file heuristic |
| **TRIAGE** | Task failed `max_retries` times | `{action, reason, ...}` | `None` → auto-shelve (halt) |
| **DECOMPOSE** | Task completed, find follow-ups | `[{title, spec, files, priority}]` | `None` → no follow-ups (halt) |
| **PROBE** | Generate research assignment | `{research_message, focus_area}` | `None` → no probe sent (halt) |
| **HEALTH_AUDIT** | Periodic queue health check | `{health, issues, recommendations}` | `None` → skip audit (halt) |

### Fallback Philosophy

- **Safe situations** (DISPATCH, HARVEST): Return a conservative default so the engine can proceed without the LLM
- **Judgment situations** (TRIAGE, DECOMPOSE, PROBE, HEALTH_AUDIT): Return `None` to halt — these decisions genuinely need intelligence

---

## DISPATCH — Task Assignment

**Trigger:** Idle agents detected during tick

**Prompt receives:**
- Current state snapshot (compact JSON)
- List of idle agents
- Agent expertise from config

**LLM considers:**
1. File lock ownership — prefer agents who own the relevant files
2. Expertise match — assign tasks matching the agent's domain
3. No file conflicts — don't assign tasks whose files overlap with running tasks
4. Priority — lower number = higher priority

**Response format:**
```json
{
  "actions": [
    {"agent": "research-backend", "task_id": "T015", "reason": "Backend expertise matches API task"},
    {"agent": "research-frontend", "task_id": "T022", "reason": "UI component work"}
  ]
}
```

**Fallback behavior:**
If LLM unavailable, returns `{actions: [], fallback: true}`. The engine then uses `find_best_task()`:
1. Tasks already assigned to this agent
2. Unassigned tasks with matching file locks
3. Any ready task without file conflicts

---

## HARVEST — Completion Judgment

**Trigger:** Agent went idle but task is still marked `running`

**Prompt receives:**
- Task details (ID, title, spec, acceptance criteria)
- Agent's recent session tail (~3000 chars from JSONL)
- Report file names

**LLM judges:**
- Did the agent complete the task successfully?
- Is it still working?
- Did it fail?

**Response format:**
```json
{
  "verdict": "completed",
  "reason": "Agent implemented the caching layer and tests pass",
  "summary": "Added Redis caching middleware. 5 tests added, all passing."
}
```

**Verdicts:**
| Verdict | Engine Action |
|---------|---------------|
| `"completed"` | Run self-reflection gate → complete or fail |
| `"failed"` | Record failure → requeue or triage |
| `"working"` | Leave as-is (agent still running) |
| `"unknown"` | Trust report file if it exists |

---

## TRIAGE — Failure Management

**Trigger:** Task has failed `max_retries` times (default 3)

**Prompt receives:**
- Task details
- Failure history (last 3 attempts with reasons, agents, sources)

**LLM chooses one action:**

### SHELVE
```json
{"action": "shelve", "reason": "Requires external dependency not available"}
```
Task moved to shelved state. Won't be dispatched again.

### REWRITE
```json
{"action": "rewrite", "new_spec": "Complete rewritten specification...", "reason": "Original spec was ambiguous"}
```
Task spec is replaced, marked as rewritten, requeued.

### REASSIGN
```json
{"action": "reassign", "suggested_agent": "backend", "reason": "Frontend agent keeps failing on DB queries"}
```
Task assigned to suggested agent, requeued.

### SPLIT
```json
{
  "action": "split",
  "subtasks": [
    {"title": "Add user model", "spec": "...", "files": ["src/models/user.py"], "priority": 1},
    {"title": "Add auth endpoints", "spec": "...", "files": ["src/api/auth.py"], "priority": 2}
  ],
  "reason": "Task too large for single agent"
}
```
Original task shelved, subtasks added to queue (up to 4).

---

## DECOMPOSE — Follow-Up Generation

**Trigger:** Task just completed successfully

**Prompt receives:**
- Completed task details
- Git diff stat from the project
- Agent session summary
- Existing task titles (to avoid duplicates)
- Hot files (files touched by multiple tasks)

**Response format:**
```json
[
  {"title": "Add integration tests for caching", "spec": "...", "files": ["tests/test_cache.py"], "priority": 2, "depends_on": []},
  {"title": "Add cache invalidation logic", "spec": "...", "files": ["src/cache.py"], "priority": 1, "depends_on": []}
]
```

**Rules:**
- 0-4 follow-up tasks
- Must specify files to modify (create new files when possible)
- `depends_on` only for genuine data dependencies
- Titles checked against existing tasks to prevent duplicates

---

## PROBE — Research Assignment

**Trigger:** Agent is idle and no matching tasks in queue

**Prompt receives:**
- Agent profile (name, expertise, research focus, codebase focus, competitors)
- Current state snapshot

**Response format:**
```json
{
  "research_message": "Study the authentication module in src/api/auth.py...",
  "focus_area": "authentication patterns"
}
```

The research message is sent to the agent via tmux. The agent studies the codebase and creates `DISCOVERED-*.json` files.

### Probe Cooldowns

| Mode | Cooldown | Condition |
|------|----------|-----------|
| Normal | 20 minutes | Agent has no matching tasks |
| Forced | 10 minutes | Queue is thin (fewer ready tasks than agents) |

---

## LLM Configuration

The brain uses the Anthropic SDK with these settings:

```python
client = AsyncAnthropic(
    base_url=cfg.base_url,
    auth_token=cfg.auth_token,
    timeout=cfg.timeout,
)

response = await client.messages.create(
    model=cfg.model,
    system="You are a precise JSON-only orchestrator brain. Reply with ONLY valid JSON, no markdown.",
    messages=[{"role": "user", "content": prompt}],
    max_tokens=cfg.max_tokens,
    temperature=0.3,
)
```

**Key settings:**
- `temperature=0.3` — low randomness for consistent decisions
- System prompt enforces JSON-only output
- `timeout` defaults to 3000 seconds (long enough for complex prompts)

---

## JSON Parsing

The brain has robust JSON extraction:

1. **Direct parse** — `json.loads(text)`
2. **Markdown fences** — extract from `` ```json ... ``` `` blocks
3. **Raw extraction** — find first `{...}` or `[...]` with balanced braces

This handles models that wrap JSON in explanation text or markdown.

---

## Token Tracking

Every LLM call emits a `llm_call` event with token counts:

```json
{"type": "llm_call", "situation": "dispatch", "tokens": 1847}
```

The Brain page on the dashboard shows cumulative token usage per situation type.
