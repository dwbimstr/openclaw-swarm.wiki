# 🏗 Architecture

## System Overview

OpenClaw Swarm is a **single-process** Python application that runs both the orchestration engine and a web dashboard inside one uvicorn server. The engine uses APScheduler for adaptive-interval ticking.

```
                    ┌──────────────────────┐
                    │      uvicorn         │
                    │  (single process)    │
                    │                      │
                    │  ┌────────────────┐  │
                    │  │   FastAPI App   │  │
                    │  │  (web/app.py)   │  │
                    │  └───────┬────────┘  │
                    │          │            │
                    │  ┌───────▼────────┐  │
                    │  │  APScheduler   │  │
                    │  │  (engine.py)   │  │
                    │  └───────┬────────┘  │
                    └──────────┼──────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
      ┌───────▼──────┐ ┌──────▼───────┐ ┌──────▼──────┐
      │  LLM Brain   │ │  State Store │ │   Workers   │
      │ (brain.py)   │ │ (state.py)   │ │(workers.py) │
      │  Anthropic   │ │  FSM + JSON  │ │  tmux + CLI │
      └──────────────┘ └──────────────┘ └──────┬──────┘
                                               │
                                    ┌──────────▼──────────┐
                                    │   tmux: agents       │
                                    │  ┌────┐┌────┐┌────┐ │
                                    │  │ w1 ││ w2 ││ w3 │ │
                                    │  └────┘└────┘└────┘ │
                                    └─────────────────────┘
```

---

## Module Map

| Module | Lines | Responsibility |
|--------|-------|----------------|
| `engine.py` | ~400 | Tick loop, sub-operations (harvest, dispatch, stale, probe) |
| `brain.py` | ~250 | LLM prompts, `consult()`, JSON parsing, fallbacks |
| `models.py` | ~300 | Pydantic schemas: Task, SwarmState, Situation enum, V1 migration |
| `state.py` | ~300 | FSM transitions, StateStore (file-locked JSON), event bus |
| `workers.py` | ~350 | TmuxBackend, DiscordNotifier, WebNotifier, message builders |
| `config.py` | ~150 | YAML loader, Pydantic config models, singleton |
| `cli.py` | ~300 | Typer CLI: init, run, status, dispatch, migrate, version |
| `web/app.py` | ~250 | FastAPI endpoints, SSE streaming, lifespan |

---

## The Tick Loop

Every engine cycle (`tick()`) follows this sequence:

```
tick()
  │
  ├── 1. Load state from queue.json
  │
  ├── 2. Check: mission complete? (all tasks done → stop)
  │
  ├── 3. Harvest discoveries (scan discovered/ dir)
  │
  ├── 4. Harvest & gate completed work
  │     ├── LLM HARVEST judgment (completed/failed/working?)
  │     ├── Self-reflection gate (parse agent's verdict block)
  │     └── Decompose follow-ups (LLM DECOMPOSE)
  │
  ├── 5. Detect stale tasks (agent idle but task marked running)
  │     ├── Increment stale_count
  │     └── Triage if over max_retries (LLM TRIAGE)
  │
  ├── 6. Dispatch to idle agents
  │     ├── LLM DISPATCH (expertise-matched)
  │     └── Deterministic fallback (priority-ordered)
  │
  ├── 7. Research probes (idle agents with no matching tasks)
  │     ├── Normal: 20min cooldown, skip if tasks available
  │     └── Forced: 10min cooldown when queue is thin
  │
  └── 8. Discord heartbeat (every 15 min)
```

### Adaptive Interval

The scheduler adjusts its tick interval based on activity:

| Condition | Interval |
|-----------|----------|
| Something happened this tick OR last tick | `fast_interval_sec` (default 120s) |
| Nothing happened for 2 consecutive ticks | `slow_interval_sec` (default 300s) |

This prevents burning API tokens when nothing is happening while staying responsive during active periods.

---

## Task State Machine (FSM)

All status transitions are enforced by a finite state machine using the `transitions` library. Invalid transitions are rejected.

```
                    ┌─────────┐
                    │  READY  │◄────────────────────┐
                    └────┬────┘                     │
                         │                          │
                    dispatch/assign              requeue
                         │                          │
                    ┌────▼─────┐              ┌─────┴────┐
                    │ ASSIGNED │              │  FAILED   │
                    └────┬─────┘              └─────▲────┘
                         │                          │
                       start                      fail
                         │                          │
                    ┌────▼─────┐              ┌─────┴────┐
                    │ RUNNING  │──────────────│  (gate)   │
                    └────┬─────┘              └──────────┘
                         │
                      complete
                         │
                    ┌────▼────┐
                    │  DONE   │ → moved to completed[]
                    └─────────┘

    Any active state ──shelve──▶ SHELVED ──unshelve──▶ READY
    READY ──block──▶ BLOCKED ──unblock──▶ READY
```

### Valid Transitions

| Trigger | Source | Destination |
|---------|--------|-------------|
| `dispatch` | ready | running |
| `assign` | ready | assigned |
| `start` | assigned | running |
| `complete` | running | done |
| `fail` | running | failed |
| `requeue` | failed, assigned, running, ready | ready |
| `shelve` | ready, failed, running, assigned | shelved |
| `unshelve` | shelved | ready |
| `block` | ready | blocked |
| `unblock` | blocked | ready |

---

## Event Sourcing

Every mutation emits an event that is:

1. **Persisted** to `events.jsonl` (append-only JSONL)
2. **Broadcast** via async queue to SSE clients (dashboard)

```python
emit("dispatched", task_id="T015", agent="research-backend")
```

Events are the source of truth for the Brain page, Events page, and debugging.

### Event Types

| Event | When |
|-------|------|
| `tick` | Every engine cycle |
| `dispatched` | Task sent to agent |
| `completed` | Task passed gate |
| `task_failed` | Task failed harvest/gate |
| `requeued` | Task moved back to ready |
| `task_shelved` | Task shelved (triage or manual) |
| `task_added` | New task added (discovery/decompose) |
| `stale_detected` | Agent idle with running task |
| `llm_call` | LLM brain consulted |
| `llm_call_error` | LLM call failed |
| `engine_started` | Engine started |
| `engine_stopped` | Engine stopped |
| `mission_complete` | All tasks done |
| `research_probe` | Research probe sent |
| `decomposed` | Follow-up tasks generated |
| `notification` | Message sent to dashboard |

---

## File Locking

The state store uses `fcntl.flock()` for atomic file writes:

```python
with open(lock_file, "w") as lf:
    fcntl.flock(lf, LOCK_EX)     # Exclusive lock
    # write queue.json atomically (tmp + os.replace)
    fcntl.flock(lf, LOCK_UN)     # Release
```

This prevents corruption when multiple processes (shouldn't happen but safety net) try to write simultaneously.

### Task File Locks

Separate from the write lock, `file_locks` in `swarm.yaml` maps file paths to agent IDs:

```yaml
file_locks:
  "src/api/": research-backend
  "src/components/": research-frontend
```

The engine checks these before dispatch to prevent two agents from editing the same files.

---

## Protocol-Based Backends

Workers and notifiers use Python `Protocol` classes, making them swappable:

```python
@runtime_checkable
class WorkerBackend(Protocol):
    def dispatch(self, agent_id: str, message: str) -> bool: ...
    def status(self, agent_id: str) -> AgentStatus: ...
    def all_statuses(self) -> dict[str, AgentStatus]: ...
    def session_tail(self, agent_id: str, max_chars: int) -> str: ...

@runtime_checkable
class NotifierBackend(Protocol):
    def notify(self, message: str) -> bool: ...
```

### Current Implementations

| Protocol | Implementation | Notes |
|----------|---------------|-------|
| `WorkerBackend` | `TmuxBackend` | Dispatches via `tmux send-keys`, reads sessions from JSONL |
| `NotifierBackend` | `DiscordNotifier` | Sends via `openclaw message send` CLI |
| `NotifierBackend` | `WebNotifier` | Pushes to SSE event queue |

### Adding Your Own

To add a Docker backend:

```python
class DockerBackend:
    def dispatch(self, agent_id: str, message: str) -> bool:
        # Send to docker container
        ...
    def status(self, agent_id: str) -> AgentStatus:
        # Check container health
        ...
```

---

## Data Flow

### Dispatch Flow

```
idle agent detected
    │
    ▼
LLM DISPATCH consult
    │
    ├── LLM returns {actions: [{agent, task_id}]}
    │   └── FSM: ready → running
    │       └── tmux send-keys: task message
    │
    └── LLM unavailable → deterministic fallback
        └── find_best_task(agent_id)
            └── priority: assigned > lock-matching > any ready
```

### Harvest Flow

```
agent finished (tmux idle, task marked running)
    │
    ▼
LLM HARVEST judgment
    │
    ├── verdict: "completed"
    │   └── Self-reflection gate
    │       ├── PASS → FSM: running → done → completed[]
    │       │          └── LLM DECOMPOSE follow-ups
    │       └── FAIL → record failure → maybe TRIAGE
    │
    ├── verdict: "failed"
    │   └── record failure → requeue or TRIAGE
    │
    └── verdict: "working"
        └── leave as-is (agent still running)
```

See [[Brain and LLM]] and [[Quality Systems]] for deep dives.
