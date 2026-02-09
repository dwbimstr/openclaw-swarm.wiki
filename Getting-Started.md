# 🚀 Getting Started

## Prerequisites

- **Python 3.10+**
- **tmux** — agents run in tmux windows
- **OpenClaw CLI** — `openclaw agent` command for dispatching to agents
- **LLM API access** — Anthropic, z.ai, or any Anthropic-compatible endpoint

## Installation

### From GitHub (recommended)

```bash
pip install git+https://github.com/dwbimstr/openclaw-swarm.git
```

### From source (development)

```bash
git clone https://github.com/dwbimstr/openclaw-swarm.git
cd openclaw-swarm
pip install -e .
```

### Verify installation

```bash
openclaw-swarm version
# 🐾 OpenClaw Swarm v0.1.0
```

---

## Initialize a Workspace

```bash
cd ~/my-project
openclaw-swarm init
```

This creates:

| File | Purpose |
|------|---------|
| `swarm.yaml` | Main configuration — LLM, agents, paths, engine settings |
| `queue.json` | Task queue (starts empty, v2 format) |
| `events.jsonl` | Audit log of all engine events |
| `discovered/` | Directory where agents drop discovered task files |

### Re-initialize (overwrite)

```bash
openclaw-swarm init --force
```

---

## Configure `swarm.yaml`

Open the generated `swarm.yaml` and configure these essential sections:

### 1. LLM Provider

```yaml
llm:
  provider: anthropic
  model: claude-sonnet-4-20250514
  base_url: https://api.anthropic.com
  auth_token: "${ANTHROPIC_API_KEY}"  # env var or paste directly
  timeout: 3000
  max_tokens: 4096
```

> **Tip:** Works with any Anthropic-compatible API. For z.ai, set `base_url: https://api.z.ai/api/anthropic`.

### 2. Define Your Agents

Each agent maps to a tmux window:

```yaml
agents:
  research-backend:
    window: backend
    name: Backend Expert
    emoji: "⚙️"
    expertise: "API design, databases, performance optimization"
    research_focus: ["caching strategies", "query optimization"]
    codebase_focus: ["src/api/", "src/db/"]

  research-frontend:
    window: frontend
    name: UI Specialist
    emoji: "🎨"
    expertise: "React, CSS, accessibility, component design"
    research_focus: ["component patterns", "state management"]
    codebase_focus: ["src/components/", "src/hooks/"]
```

### 3. Set Paths

```yaml
paths:
  openclaw_home: ~/.openclaw
  workspace: ~/.openclaw/workspace
  queue_file: ./queue.json           # relative to where you run
  event_log: ./events.jsonl
  codepuppy: ~/projects/my-app       # your project root
  discovered_dir: ./discovered
  sessions_root: ~/.openclaw/agents
```

See [[Configuration Reference]] for all fields.

---

## Set Up tmux

Create a tmux session with one window per agent:

```bash
# Create the session
tmux new-session -s agents -n backend -d

# Add windows for each agent
tmux new-window -t agents -n frontend
tmux new-window -t agents -n testing
tmux new-window -t agents -n docs
```

> **Important:** The window names must match the `window:` field in your agent definitions.

Verify:

```bash
tmux list-windows -t agents
# 0: backend* ...
# 1: frontend- ...
# 2: testing- ...
# 3: docs- ...
```

---

## Add Tasks to the Queue

### Option A: Edit `queue.json` directly

```json
{
  "version": 2,
  "tasks": [
    {
      "id": "T001",
      "title": "Add user authentication",
      "spec": "Implement JWT-based auth with login/register endpoints...",
      "files": ["src/api/auth.py", "src/models/user.py"],
      "priority": 1,
      "depends_on": [],
      "acceptance": "Tests pass. Login returns valid JWT."
    }
  ],
  "completed": []
}
```

### Option B: Let agents discover tasks

Start the swarm with an empty queue. Idle agents receive **research probes** and create `DISCOVERED-*.json` files automatically:

```json
// discovered/DISCOVERED-RESEARCH-add-caching.json
{
  "title": "Add Redis caching layer",
  "spec": "Implement caching for frequently accessed endpoints...",
  "files": ["src/cache.py", "src/api/middleware.py"],
  "priority": 2,
  "depends_on": []
}
```

---

## Launch the Swarm

```bash
openclaw-swarm run
```

You'll see:

```
🐾 OpenClaw Swarm v0.1.0
   Engine: adaptive 120s / 300s
   Web:    http://0.0.0.0:8420
   LLM:    anthropic/claude-sonnet-4-20250514
   Agents: 4
```

### What happens on first tick:

1. Engine loads `queue.json`
2. Checks all agent statuses via tmux
3. Dispatches tasks to idle agents (LLM-powered matching)
4. Starts the adaptive tick loop (fast when busy, slow when idle)
5. Dashboard is live at `http://localhost:8420`

---

## Monitor Progress

### Dashboard

Open `http://localhost:8420` in your browser:

- **Overview** — progress bar, agent grid, recent events
- **Tasks** — full queue with status, filters, manual actions
- **Agents** — per-agent status, current task, session tails
- **Brain** — LLM call history, token usage
- **Events** — real-time SSE event stream
- **Locks** — file lock visualization

See [[Dashboard Guide]] for details.

### CLI

```bash
openclaw-swarm status
```

Shows a rich terminal table with agent statuses and queue summary.

### One-shot dispatch

```bash
openclaw-swarm dispatch
```

Runs a single engine tick (useful for debugging).

---

## Next Steps

- [[Configuration Reference]] — tune engine intervals, agent timeout, etc.
- [[Brain and LLM]] — understand how the LLM makes dispatch/harvest/triage decisions
- [[Quality Systems]] — learn about self-reflection gates and agent-as-judge
- [[Troubleshooting]] — if something goes wrong
