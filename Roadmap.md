# 🗺️ Roadmap

## Current Status: v0.1.0

**Released:** February 2026

### What's Working

- ✅ Adaptive tick engine with LLM brain
- ✅ 6 brain situations: DISPATCH, HARVEST, TRIAGE, DECOMPOSE, PROBE, HEALTH_AUDIT
- ✅ Self-reflection gate + agent-as-judge quality systems
- ✅ FSM-enforced task state transitions
- ✅ tmux-based agent lifecycle management
- ✅ React dashboard with 6 pages + SSE real-time streaming
- ✅ CLI: init, run, status, dispatch, migrate, version
- ✅ File lock conflict detection
- ✅ Task discovery protocol (agents propose new tasks)
- ✅ V1 → V2 queue migration
- ✅ Discord notifications
- ✅ pip-installable package with pre-built dashboard

---

## Planned: v0.2.0

### Task Management API
- `POST /api/tasks` — add tasks via API
- `PATCH /api/tasks/{id}` — edit task spec/priority
- `DELETE /api/tasks/{id}` — remove tasks
- Bulk operations (shelve all failed, reprioritize batch)

### Agent Backends
- **Docker backend** — run agents in containers instead of tmux
- **SSH backend** — dispatch to remote machines
- **Kubernetes backend** — scale agents dynamically

### Dashboard Improvements
- Task dependency graph visualization
- Token cost tracking over time (charts)
- Agent performance metrics (completion rate, avg time)
- Dark/light theme toggle
- Mobile-responsive layout

### Engine Enhancements
- Configurable gate threshold (currently hardcoded 0.6)
- Weighted expertise matching for dispatch
- Task priority decay (old tasks get higher priority over time)
- Automatic queue health audits on schedule

---

## Planned: v0.3.0

### Multi-Project Support
- Run multiple projects from one swarm instance
- Shared agent pool across projects
- Per-project dashboards

### Notification Channels
- Slack webhook integration
- Email digest (daily/weekly)
- Custom webhook endpoints

### Persistence Backends
- SQLite backend (replace JSON files)
- PostgreSQL backend for multi-instance
- Redis for real-time state sharing

### Observability
- OpenTelemetry traces for engine cycles
- Prometheus metrics endpoint
- Grafana dashboard template

---

## Ideas / Backlog

- [ ] Agent skill learning (track what each agent is good at over time)
- [ ] Automatic agent scaling (spin up more tmux windows when queue is deep)
- [ ] Task templates library (common tasks as reusable templates)
- [ ] Git integration (auto-commit after task completion, branch-per-task)
- [ ] CI/CD integration (run tests automatically, block merges on failures)
- [ ] Web-based task editor (create/edit tasks from the dashboard)
- [ ] Agent chat (send messages to agents from the dashboard)
- [ ] Plugin system (custom brain situations, custom backends)
- [ ] Replay mode (replay events.jsonl to recreate state)

---

## Contributing

### Getting Started

```bash
git clone https://github.com/dwbimstr/openclaw-swarm.git
cd openclaw-swarm
pip install -e ".[dev]"
```

### Project Structure

```
openclaw-swarm/
├── pyproject.toml              # Package config
├── README.md
├── LICENSE
├── src/openclaw_swarm/
│   ├── __init__.py             # Version
│   ├── __main__.py             # Entry point
│   ├── brain.py                # LLM decision engine
│   ├── cli.py                  # Typer CLI
│   ├── config.py               # YAML config loader
│   ├── engine.py               # Tick loop
│   ├── models.py               # Pydantic schemas
│   ├── state.py                # FSM + state store
│   ├── workers.py              # Backends + message builders
│   └── web/
│       ├── app.py              # FastAPI app
│       ├── dashboard/          # React source
│       └── static/dist/        # Pre-built dashboard
```

### Development Workflow

1. Fork the repo
2. Create a feature branch
3. Make changes
4. Test locally: `openclaw-swarm run -v`
5. If you changed the dashboard: `cd web/dashboard && npm run build`
6. Submit a PR

### Code Style

- Python: follow existing patterns (Pydantic models, Protocol classes, type hints)
- TypeScript: React functional components, Tailwind CSS
- Commits: [Conventional Commits](https://www.conventionalcommits.org/)

---

## Changelog

### v0.1.0 (2026-02-09)

- Initial release
- 11 Python modules, ~2500 lines
- React dashboard with 6 pages, ~1600 lines
- CLI with 6 commands
- Full documentation wiki
