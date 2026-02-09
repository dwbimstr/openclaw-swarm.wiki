# 💻 CLI Reference

The `openclaw-swarm` CLI is built with [Typer](https://typer.tiangolo.com/) and provides rich terminal output via [Rich](https://rich.readthedocs.io/).

## Global Options

```bash
openclaw-swarm --help
openclaw-swarm --install-completion   # Install shell completions
openclaw-swarm --show-completion      # Show completion script
```

---

## Commands

### `init` — Initialize Workspace

```bash
openclaw-swarm init [PATH] [--force/-f]
```

| Argument/Flag | Default | Description |
|---------------|---------|-------------|
| `PATH` | `.` (current dir) | Directory to initialize |
| `--force / -f` | `false` | Overwrite existing `swarm.yaml` |

**Creates:**
- `swarm.yaml` — fully commented configuration template
- `queue.json` — empty v2 task queue
- `events.jsonl` — empty event log
- `discovered/` — directory for agent-discovered tasks

**Example:**
```bash
mkdir ~/my-swarm && cd ~/my-swarm
openclaw-swarm init

# Or initialize a specific directory
openclaw-swarm init ~/projects/my-swarm

# Overwrite existing config
openclaw-swarm init --force
```

---

### `run` — Start Engine + Dashboard

```bash
openclaw-swarm run [--host HOST] [--port PORT] [-v/--verbose] [-c/--config PATH]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--host` | from `swarm.yaml` | Override bind host |
| `--port` | from `swarm.yaml` | Override bind port |
| `-v / --verbose` | `false` | Debug-level logging |
| `-c / --config` | auto-detect | Explicit path to `swarm.yaml` |

**What it does:**
1. Loads configuration from `swarm.yaml`
2. Starts uvicorn with FastAPI app
3. Engine scheduler starts on app lifespan
4. First tick runs immediately
5. Dashboard available at `http://host:port`

**Config search order** (when `-c` not provided):
1. `./swarm.yaml` (current directory)
2. Package root `swarm.yaml`
3. `~/.openclaw/workspace/workqueue/swarm.yaml`

**Example:**
```bash
# Default
openclaw-swarm run

# Custom port with verbose logging
openclaw-swarm run --port 9000 -v

# Explicit config file
openclaw-swarm run -c /path/to/swarm.yaml
```

---

### `status` — Print Status Table

```bash
openclaw-swarm status [-c/--config PATH]
```

Prints a rich terminal table showing:

- **Workers table** — agent name, status (🔄 working / ⏸️ idle / 💀 dead), current task
- **Queue table** — task ID, priority, status, title, assigned agent, failure count
- **Summary** — completed count, shelved count

**Example output:**
```
═══════════════════════════════════════════════════
  🐾 Swarm Status — 25/45 tasks complete (56%)
═══════════════════════════════════════════════════
            🤖 Workers
┌──────────┬──────────────┬────────────────────┐
│ Agent    │ Status       │ Task               │
├──────────┼──────────────┼────────────────────┤
│ ⚙️ back  │ �� working   │ [T031] Add caching │
│ 🎨 front │ ⏸️  idle      │                    │
│ 🧪 test  │ 🔄 working   │ [T028] Unit tests  │
└──────────┴──────────────┴────────────────────┘
```

---

### `dispatch` — One-Shot Cycle

```bash
openclaw-swarm dispatch [-c/--config PATH]
```

Runs a single engine tick (the full cycle: harvest → dispatch → probe). Useful for:

- **Debugging** — see what the engine would do
- **Manual control** — trigger a dispatch without the scheduler
- **Testing** — verify config is correct

---

### `migrate` — V1 → V2 Migration

```bash
openclaw-swarm migrate [-c/--config PATH]
```

Explicitly migrates a v1 `queue.json` to v2 format:

- Creates a backup at `queue.pre-swarm`
- Extracts failure history from spec-embedded markers into `FailureRecord` list
- Cleans spec text of pollution
- Converts `in_progress` status to `running`
- Reports task and completion counts

> **Note:** The engine auto-migrates on first load, so this is only needed for manual/dry-run scenarios.

---

### `version` — Print Version

```bash
openclaw-swarm version
```

Output:
```
🐾 OpenClaw Swarm v0.1.0
```

---

## Shell Completions

Install tab-completion for your shell:

```bash
# Bash
openclaw-swarm --install-completion bash

# Zsh
openclaw-swarm --install-completion zsh

# Fish
openclaw-swarm --install-completion fish

# PowerShell
openclaw-swarm --install-completion powershell
```

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Configuration error (missing swarm.yaml, invalid config) |
| `1` | Init refused (swarm.yaml exists, use `--force`) |
| `2` | Typer usage error (wrong arguments) |
