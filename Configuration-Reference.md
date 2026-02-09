# ⚙️ Configuration Reference

All configuration lives in `swarm.yaml`. Generate a commented template with:

```bash
openclaw-swarm init
```

---

## `llm` — LLM Provider

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `provider` | string | `"anthropic"` | Provider name (informational) |
| `model` | string | `"claude-sonnet-4-20250514"` | Model identifier |
| `base_url` | string | `"https://api.anthropic.com"` | API endpoint URL |
| `auth_token` | string | `""` | API key. Supports `${ENV_VAR}` syntax |
| `timeout` | int | `3000` | Request timeout in seconds |
| `max_tokens` | int | `4096` | Max tokens per LLM response |

### Examples

**Anthropic direct:**
```yaml
llm:
  provider: anthropic
  model: claude-sonnet-4-20250514
  base_url: https://api.anthropic.com
  auth_token: sk-ant-...
```

**z.ai (Anthropic-compatible):**
```yaml
llm:
  provider: zai
  model: glm-4.7
  base_url: https://api.z.ai/api/anthropic
  auth_token: your-zai-key
```

**Local proxy:**
```yaml
llm:
  provider: local
  model: my-model
  base_url: http://localhost:8000
  auth_token: unused
```

---

## `paths` — File Paths

All paths support `~` expansion.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `openclaw_home` | path | `~/.openclaw` | OpenClaw home directory |
| `workspace` | path | `~/.openclaw/workspace` | Workspace root |
| `queue_file` | path | `~/.openclaw/workspace/workqueue/queue.json` | Task queue JSON |
| `event_log` | path | `~/.openclaw/workspace/workqueue/events.jsonl` | Event audit log |
| `lock_file` | path | `~/.openclaw/workspace/workqueue/.lock` | File lock for atomic writes |
| `codepuppy` | path | `~/.openclaw/workspace/codepuppy-openclaw` | Project source code root |
| `discovered_dir` | path | `~/.openclaw/workspace/workqueue/discovered` | Where agents drop discovered tasks |
| `sessions_root` | path | `~/.openclaw/agents` | Agent session storage |

---

## `project` — Project Info

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | string | `"my-project"` | Project name (used in notifications) |
| `venv` | string | `".venv/bin/python"` | Python venv path (sent to agents) |
| `test_cmd` | string | `".venv/bin/python -m pytest tests/ -q"` | Test command (sent to agents) |

---

## `engine` — Engine Tuning

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `fast_interval_sec` | int | `120` | Tick interval when active (seconds) |
| `slow_interval_sec` | int | `300` | Tick interval when idle (seconds) |
| `heartbeat_interval_sec` | int | `900` | Discord heartbeat interval (seconds) |
| `max_retries` | int | `3` | Failures before LLM triage kicks in |
| `dispatch_delay_sec` | int | `3` | Pause between consecutive dispatches |
| `agent_timeout` | int | `600` | Seconds before an agent is considered stale |

### Tuning Guide

| Scenario | Recommendation |
|----------|---------------|
| **Fast iteration** | `fast_interval_sec: 60`, `slow_interval_sec: 120` |
| **Cost-conscious** | `fast_interval_sec: 300`, `slow_interval_sec: 600` |
| **Many agents (8+)** | `dispatch_delay_sec: 5` (avoid tmux race conditions) |
| **Long-running tasks** | `agent_timeout: 1800` (30 min) |
| **Fragile tasks** | `max_retries: 5` (more chances before triage) |

---

## `web` — Dashboard

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `host` | string | `"0.0.0.0"` | Bind address |
| `port` | int | `8420` | Bind port |

---

## `notifications` — Notification Channels

### Discord

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `notifications.discord.enabled` | bool | `false` | Enable Discord notifications |
| `notifications.discord.channel` | string | `""` | Discord channel name |

### Web (SSE)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `notifications.web.enabled` | bool | `true` | Enable dashboard notifications |

---

## `tmux` — Tmux Session

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `session` | string | `"agents"` | Tmux session name where agents run |

---

## `agents` — Agent Definitions

Each agent is a key under `agents:` with the following fields:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `window` | string | **yes** | Tmux window name (must exist in the session) |
| `name` | string | no | Display name |
| `emoji` | string | no | Emoji for dashboard/notifications |
| `phase` | string | no | Current mission phase |
| `expertise` | string | no | Free-text expertise description (used by LLM DISPATCH) |
| `competitors` | list[str] | no | Competitor products to research |
| `research_focus` | list[str] | no | Areas for research probes |
| `codebase_focus` | list[str] | no | File/directory paths this agent specializes in |

### Example: Full Agent Definition

```yaml
agents:
  research-backend:
    window: backend
    name: Backend Architect
    emoji: "⚙️"
    phase: "Phase 2: Core Features"
    expertise: "FastAPI, SQLAlchemy, Redis, async Python, API design"
    competitors: ["competitor-api", "alternative-service"]
    research_focus:
      - "Caching layer implementation"
      - "Database query optimization"
      - "Rate limiting patterns"
    codebase_focus:
      - "src/api/"
      - "src/db/"
      - "src/cache/"
```

### Agent ID vs Window Name

- **Agent ID** = the YAML key (e.g., `research-backend`)
- **Window name** = the tmux window (e.g., `backend`)

The engine maps between them. The LLM brain sees agent IDs; tmux uses window names.

---

## `file_locks` — File Ownership

Defined in `queue.json` (not `swarm.yaml`):

```json
{
  "file_locks": {
    "src/api/": "research-backend",
    "src/components/": "research-frontend",
    "tests/": "research-testing"
  }
}
```

Rules:
- Prefix matching: `"src/api/"` locks all files under that directory
- The engine checks locks before dispatch
- Violations are logged but not fatal (soft locks)

---

## Complete Example

```yaml
llm:
  provider: anthropic
  model: claude-sonnet-4-20250514
  base_url: https://api.anthropic.com
  auth_token: "${ANTHROPIC_API_KEY}"
  timeout: 3000
  max_tokens: 4096

paths:
  openclaw_home: ~/.openclaw
  workspace: ~/.openclaw/workspace
  queue_file: ~/.openclaw/workspace/workqueue/queue.json
  event_log: ~/.openclaw/workspace/workqueue/events.jsonl
  lock_file: ~/.openclaw/workspace/workqueue/.lock
  codepuppy: ~/projects/my-app
  discovered_dir: ~/.openclaw/workspace/workqueue/discovered
  sessions_root: ~/.openclaw/agents

project:
  name: my-app
  venv: .venv/bin/python
  test_cmd: ".venv/bin/python -m pytest tests/ -q"

engine:
  fast_interval_sec: 120
  slow_interval_sec: 300
  heartbeat_interval_sec: 900
  max_retries: 3
  dispatch_delay_sec: 3
  agent_timeout: 600

web:
  host: 0.0.0.0
  port: 8420

notifications:
  discord:
    enabled: true
    channel: swarm-status
  web:
    enabled: true

tmux:
  session: agents

agents:
  research-backend:
    window: backend
    name: Backend Expert
    emoji: "⚙️"
    expertise: "API design, databases, caching"
    research_focus: ["query optimization", "caching patterns"]
    codebase_focus: ["src/api/", "src/db/"]

  research-frontend:
    window: frontend
    name: UI Specialist
    emoji: "🎨"
    expertise: "React, TypeScript, CSS, accessibility"
    research_focus: ["component patterns", "state management"]
    codebase_focus: ["src/components/", "src/hooks/"]

  research-testing:
    window: testing
    name: QA Engineer
    emoji: "��"
    expertise: "pytest, integration testing, mocking"
    research_focus: ["test coverage gaps", "edge cases"]
    codebase_focus: ["tests/"]

  research-docs:
    window: docs
    name: Documentation Lead
    emoji: "📚"
    expertise: "API docs, tutorials, architecture docs"
    research_focus: ["missing documentation", "API reference"]
    codebase_focus: ["docs/", "README.md"]
```
