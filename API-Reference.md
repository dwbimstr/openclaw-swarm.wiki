# 🌐 API Reference

The swarm runs a FastAPI web server with REST and SSE endpoints.

**Base URL:** `http://localhost:8420` (configurable in `swarm.yaml`)

---

## Dashboard

### `GET /`

Serves the React dashboard HTML. Falls back to a simple HTML page if the built dashboard isn't found.

---

## State & Status

### `GET /api/state`

Full swarm state including agent statuses.

**Response:**
```json
{
  "state": {
    "version": 2,
    "updated": "2026-02-09T00:00:00Z",
    "meta": {"project": "my-app"},
    "file_locks": {"src/api/": "research-backend"},
    "tasks": [...],
    "completed": [...]
  },
  "agents": {
    "research-backend": {
      "status": "working",
      "window": "backend",
      "name": "Backend Expert",
      "emoji": "⚙️",
      "expertise": "API design, databases"
    }
  },
  "progress": {
    "done": 25,
    "total": 45,
    "running": 3,
    "ready": 8,
    "shelved": 2
  },
  "timestamp": "2026-02-09T00:00:00Z"
}
```

### `GET /api/health`

System health check.

**Response:**
```json
{
  "status": "healthy",
  "engine": {"running": true, "cycles": 42},
  "agents": {"total": 6, "working": 4, "idle": 1, "dead": 1},
  "queue": {"done": 25, "total": 45, "ready": 8, "running": 3, "shelved": 2},
  "llm": {"provider": "anthropic", "model": "claude-sonnet-4-20250514"}
}
```

| `status` | Meaning |
|----------|---------|
| `"healthy"` | No dead agents |
| `"degraded"` | One or more agents are dead |

### `GET /api/config`

Sanitized configuration (no API keys).

**Response:**
```json
{
  "engine": {"fast_interval_sec": 120, "slow_interval_sec": 300, ...},
  "web": {"host": "0.0.0.0", "port": 8420},
  "project": {"name": "my-app", "venv": ".venv/bin/python", ...},
  "agents": {"research-backend": {"window": "backend", ...}},
  "llm": {"provider": "anthropic", "model": "claude-sonnet-4-20250514"}
}
```

---

## Events

### `GET /api/events` (SSE)

Server-Sent Events stream. Connects via EventSource.

**Event format:**
```
event: dispatched
data: {"ts": "2026-02-09T00:00:00Z", "type": "dispatched", "task_id": "T015", "agent": "research-backend"}
```

**Keepalive:** Every 30 seconds:
```
event: keepalive
data: {"ts": "2026-02-09T00:00:00Z"}
```

**Usage (JavaScript):**
```javascript
const es = new EventSource('/api/events');
es.addEventListener('dispatched', (e) => {
  console.log(JSON.parse(e.data));
});
```

### `GET /api/events/history?limit=100`

Recent events from the JSONL log.

| Param | Default | Description |
|-------|---------|-------------|
| `limit` | 100 | Max events to return |

**Response:**
```json
{
  "events": [
    {"ts": "...", "type": "tick", "cycle": 42},
    {"ts": "...", "type": "dispatched", "task_id": "T015", "agent": "research-backend"}
  ]
}
```

---

## Task Actions

### `POST /api/tasks/{task_id}/action`

Perform an action on a task.

**Request body:**
```json
{
  "action": "shelve",
  "reason": "Blocked on external dependency",
  "agent": ""
}
```

| Action | Description | Extra Fields |
|--------|-------------|-------------|
| `shelve` | Move to shelved state | `reason` (optional) |
| `unshelve` | Move back to ready | — |
| `requeue` | Force back to ready | `reason` (optional) |
| `reassign` | Change assigned agent | `agent` (required) |

**Response:**
```json
{"ok": true, "task_id": "T015", "action": "shelve"}
```

**Errors:**
- `400` — Unknown action
- `404` — Task not found or action failed (FSM rejected)

---

## Manual Triggers

### `POST /api/dispatch`

Run a manual dispatch cycle.

**Response:**
```json
{"ok": true, "message": "Dispatch cycle completed"}
```

### `POST /api/tick`

Run a full engine tick.

**Response:**
```json
{"ok": true, "something_happened": true}
```

---

## Agents

### `GET /api/agents/{agent_id}/session?max_chars=6000`

Get an agent's session tail and current status.

| Param | Default | Description |
|-------|---------|-------------|
| `max_chars` | 6000 | Max characters from session |

**Response:**
```json
{
  "agent_id": "research-backend",
  "status": "working",
  "name": "Backend Expert",
  "emoji": "⚙️",
  "expertise": "API design, databases",
  "window": "backend",
  "research_focus": ["caching", "query optimization"],
  "codebase_focus": ["src/api/", "src/db/"],
  "competitors": ["competitor-api"],
  "session_tail": "Session: abc123.jsonl | age: 5min | records: 42\n...",
  "current_task": {"id": "T015", "title": "Add caching layer", "status": "running"}
}
```

---

## File Locks

### `GET /api/file-locks`

File lock map.

**Response:**
```json
{
  "locks": {
    "src/api/": "research-backend",
    "src/components/": "research-frontend"
  },
  "by_agent": {
    "research-backend": {
      "name": "Backend Expert",
      "emoji": "⚙️",
      "files": ["src/api/", "src/db/"]
    }
  }
}
```

---

## LLM

### `GET /api/llm/history?limit=50`

Recent LLM call events.

| Param | Default | Description |
|-------|---------|-------------|
| `limit` | 50 | Max events to return |

**Response:**
```json
{
  "calls": [
    {"ts": "...", "type": "llm_call", "situation": "dispatch", "tokens": 1847},
    {"ts": "...", "type": "llm_call_error", "situation": "harvest", "error": "timeout"}
  ],
  "total": 156
}
```

---

## CORS

No CORS headers are configured by default. If you need to access the API from a different origin, add CORS middleware:

```python
from fastapi.middleware.cors import CORSMiddleware
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_methods=["*"])
```
