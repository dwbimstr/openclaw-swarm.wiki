# 📊 Dashboard Guide

The web dashboard is a React single-page app served by the same uvicorn process as the engine. It provides real-time visibility into the swarm via SSE (Server-Sent Events).

**URL:** `http://localhost:8420` (default)

---

## Navigation

The dashboard has 6 pages accessible from the left sidebar:

| Icon | Page | What It Shows |
|------|------|---------------|
| 📊 | **Overview** | High-level status: progress, agents, recent events |
| 📋 | **Tasks** | Full task queue with filters and actions |
| 🤖 | **Agents** | Per-agent details, status, session tails |
| 🧠 | **Brain** | LLM call history, token usage, decisions |
| ⚡ | **Events** | Real-time event stream |
| 🔒 | **Locks** | File lock visualization |

---

## Overview Page

The main dashboard showing at-a-glance swarm health.

### Components

- **Progress Bar** — `done/total` tasks with percentage
- **Stats Cards** — running, ready, shelved, failed counts
- **Agent Grid** — each agent as a card with status indicator:
  - 🟢 Green = working
  - 🟡 Yellow = idle
  - 🔴 Red = dead/unknown
- **Recent Events** — live-updating event feed
- **Health Status** — engine cycles, LLM provider info

### Real-Time Updates

The overview auto-refreshes via SSE. You'll see events appear as they happen — dispatches, completions, failures, research probes.

---

## Tasks Page

Detailed view of every task in the queue.

### Task Cards

Each task shows:
- **ID** — e.g., `T015`
- **Priority** — 1 (highest) to 3 (lowest)
- **Status badge** — ready ⏳ / running 🔄 / assigned 📌 / shelved 🗄️ / failed ❌ / blocked ��
- **Title** — task name
- **Agent** — assigned agent (if any)
- **Files** — files the task touches
- **Failure count** — number of retry attempts

### Task Modal

Click a task to see full details:
- Complete spec
- Acceptance criteria
- Failure history with timestamps and reasons
- Gate results (self-reflection verdict)
- Dependencies

### Actions

From the task modal, you can:
- **Shelve** — move to shelved (with reason)
- **Unshelve** — move back to ready
- **Requeue** — force back to ready state
- **Reassign** — change the assigned agent

### Filters

Filter tasks by status: All / Ready / Running / Shelved / Failed

---

## Agents Page

Per-agent monitoring and session inspection.

### Agent Cards

Each agent shows:
- **Name & emoji** from config
- **Status** — working 🔄 / idle ⏸️ / dead 💀
- **Current task** — ID and title of the running task
- **Expertise** — from config
- **Codebase focus** — directories they specialize in

### Session Tail

Click an agent to see their **recent session output** — the last ~6000 characters from their Claude Code session JSONL. This shows:
- Messages sent to/from the agent
- Tool calls made
- Code generated
- Self-reflection verdicts

---

## Brain Page

Visibility into the LLM decision engine.

### LLM Call History

Table of all `consult()` calls:
- **Timestamp** — when the call was made
- **Situation** — DISPATCH / HARVEST / TRIAGE / DECOMPOSE / PROBE
- **Tokens** — input + output tokens consumed
- **Status** — success / error / parse error

### Token Usage

Running total of tokens consumed, broken down by situation type.

### Error Tracking

LLM errors are highlighted:
- **Call errors** — API timeouts, auth failures, rate limits
- **Parse errors** — LLM returned non-JSON or malformed response

---

## Events Page

Real-time event stream — the audit log visualized.

### Event Types

Events are color-coded:
- 🟢 **Green** — positive (completed, dispatched, engine_started)
- �� **Yellow** — neutral (tick, research_probe, requeued)
- 🔴 **Red** — negative (task_failed, llm_call_error, stale_detected)

### Live Streaming

Events arrive via SSE in real-time. The page auto-scrolls to show the latest events. Keepalive pings are sent every 30 seconds to maintain the connection.

### History

The page loads the last 100 events from `events.jsonl` on mount, then streams new ones live.

---

## Locks Page

File lock visualization — which agent owns which files.

### Lock Map

Shows `file_locks` from `queue.json` grouped by agent:

```
⚙️ research-backend
  └── src/api/
  └── src/db/
  └── src/cache/

🎨 research-frontend
  └── src/components/
  └── src/hooks/
  └── src/pages/
```

### Conflict Detection

Highlights any running tasks with file overlaps (potential conflicts the engine caught and prevented).

---

## Manual Actions

The dashboard provides buttons for manual intervention:

| Action | Endpoint | What It Does |
|--------|----------|--------------|
| **Trigger Tick** | `POST /api/tick` | Run a full engine cycle |
| **Trigger Dispatch** | `POST /api/dispatch` | Run just the dispatch phase |
| **Task Actions** | `POST /api/tasks/{id}/action` | Shelve, unshelve, requeue, reassign |

These are useful when you want to:
- Force a dispatch without waiting for the next tick
- Manually shelve a poison task
- Reassign a task to a different agent
- Requeue a stuck task

---

## Customization

The dashboard is built with:
- **React 18** + TypeScript
- **Tailwind CSS** for styling
- **Vite** for building

Source lives in `src/openclaw_swarm/web/dashboard/`. To modify:

```bash
cd src/openclaw_swarm/web/dashboard
npm install
npm run dev    # Dev server with HMR
npm run build  # Build to ../static/dist/
```

The pre-built dist is bundled with the pip package, so end users never need Node.js.
