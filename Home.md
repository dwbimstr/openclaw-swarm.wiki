# 🐾 OpenClaw Swarm — Wiki

> **LLM-driven multi-agent task orchestrator for Claude Code teams**

OpenClaw Swarm coordinates multiple AI coding agents (running in tmux) through an intelligent engine that dispatches tasks, harvests results, triages failures, and decomposes follow-up work — all powered by an LLM brain.

---

## 📚 Navigation

| Page | Description |
|------|-------------|
| **[[Getting Started]]** | Installation, `init`, first run walkthrough |
| **[[Architecture]]** | Engine loop, brain situations, state machine, data flow |
| **[[Configuration Reference]]** | Complete `swarm.yaml` field reference |
| **[[CLI Reference]]** | All commands, flags, and examples |
| **[[Dashboard Guide]]** | The 6 dashboard pages and what each shows |
| **[[Brain and LLM]]** | DISPATCH, HARVEST, TRIAGE, DECOMPOSE — how the LLM decides |
| **[[Quality Systems]]** | Self-reflection gate & agent-as-judge deep dive |
| **[[API Reference]]** | REST & SSE endpoints for the web server |
| **[[Troubleshooting]]** | Common issues, FAQ, debugging tips |
| **[[Roadmap]]** | Current status, planned features, contributing |

---

## ⚡ Quick Start

```bash
# Install
pip install git+https://github.com/dwbimstr/openclaw-swarm.git

# Initialize workspace
cd your-project
openclaw-swarm init

# Configure
vim swarm.yaml   # Set API key, define agents

# Start agents tmux session
tmux new-session -s agents

# Launch
openclaw-swarm run
# → Dashboard at http://localhost:8420
```

---

## 🏗 Architecture at a Glance

```
┌─────────────────────────────────────────────────┐
│                  openclaw-swarm                  │
│                                                  │
│  ┌──────────┐   ┌───────────┐   ┌────────────┐ │
│  │  Engine   │──▶│  LLM Brain│──▶│  Decisions  │ │
│  │ (tick())  │   │ (consult) │   │  (JSON)     │ │
│  └────┬─────┘   └───────────┘   └──────┬─────┘ │
│       │                                 │        │
│  ┌────▼─────────────────────────────────▼─────┐ │
│  │              State Store (FSM)              │ │
│  │  queue.json ←→ SwarmState ←→ events.jsonl   │ │
│  └────┬───────────────────────────────────────┘ │
│       │                                          │
│  ┌────▼──────┐   ┌────────────┐   ┌───────────┐│
│  │  Workers   │   │  Dashboard  │   │ Notifiers ││
│  │  (tmux)    │   │  (React)    │   │ (Discord) ││
│  └────────────┘   └────────────┘   └───────────┘│
└─────────────────────────────────────────────────┘
        │
  ┌─────▼────────────────────────────────┐
  │         tmux session: agents          │
  │  ┌──────┐ ┌──────┐ ┌──────┐ ┌─────┐ │
  │  │agent1│ │agent2│ │agent3│ │ ... │ │
  │  └──────┘ └──────┘ └──────┘ └─────┘ │
  └──────────────────────────────────────┘
```

---

## 🔑 Key Concepts

| Concept | Description |
|---------|-------------|
| **Tick** | One engine cycle — harvest → stale-detect → dispatch → probe |
| **Brain** | LLM consulted for every decision via `consult()` |
| **Situation** | The type of decision: DISPATCH, HARVEST, TRIAGE, DECOMPOSE, PROBE, HEALTH_AUDIT |
| **Gate** | Self-reflection check — agents must include a `verdict` block in reports |
| **Discovery** | Agents can create `DISCOVERED-*.json` files to propose new tasks |
| **File Locks** | Prevents two agents from editing the same files simultaneously |
| **FSM** | All task status transitions are enforced by a finite state machine |
| **Adaptive Interval** | Engine speeds up (2 min) when active, slows down (5 min) when idle |

---

## 📦 What's Included

- **11 Python modules** — engine, brain, models, state, workers, config, CLI, web app
- **React dashboard** — pre-built, no Node.js needed for users
- **CLI tool** — `openclaw-swarm` with init, run, status, dispatch, migrate, version
- **Protocol-based backends** — swap tmux for Docker/SSH, Discord for Slack/webhooks
- **V1 migration** — auto-migrates legacy queue.json formats

---

## 📄 License

MIT — see [LICENSE](https://github.com/dwbimstr/openclaw-swarm/blob/main/LICENSE)
