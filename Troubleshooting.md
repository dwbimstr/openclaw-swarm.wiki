# 🔧 Troubleshooting

## Common Issues

### `swarm.yaml not found`

```
FileNotFoundError: swarm.yaml not found. Searched: [...]
```

**Fix:** Run from the directory containing `swarm.yaml`, or use `-c`:
```bash
openclaw-swarm run -c /path/to/swarm.yaml
```

The config search order is:
1. `./swarm.yaml`
2. Package root
3. `~/.openclaw/workspace/workqueue/swarm.yaml`

---

### Port 8420 already in use

```
ERROR: [Errno 98] Address already in use
```

**Fix:**
```bash
# Find what's using the port
lsof -i :8420

# Kill it
kill $(lsof -t -i:8420)

# Or use a different port
openclaw-swarm run --port 9000
```

---

### Agents show as "dead"

The engine checks agent status by capturing the tmux pane. If the tmux session or window doesn't exist:

```bash
# Verify tmux session exists
tmux list-sessions

# Verify windows match config
tmux list-windows -t agents

# Create missing windows
tmux new-window -t agents -n backend
```

**Checklist:**
- [ ] tmux session name matches `tmux.session` in config
- [ ] Window names match `agents.<id>.window` in config
- [ ] Agents are running (not crashed shells)

---

### LLM calls failing

```
LLM call failed for dispatch: Connection timeout
```

**Fix:**
1. Verify your API key: `echo $ANTHROPIC_API_KEY`
2. Test the endpoint: `curl -s https://api.anthropic.com/v1/messages -H "x-api-key: $KEY"`
3. Check `base_url` in config (trailing slashes matter)
4. Increase `timeout` if using slow models

The engine will fall back to deterministic dispatch when the LLM is unavailable, so it keeps working.

---

### Tasks stuck in "running" state

If an agent finishes but the task stays `running`:

1. **Stale detection** handles this automatically after `max_retries` stale cycles
2. **Manual fix:** Use the dashboard or API:
   ```bash
   curl -X POST http://localhost:8420/api/tasks/T015/action \
     -H "Content-Type: application/json" \
     -d '{"action": "requeue", "reason": "Manual unstuck"}'
   ```
3. **Check agent timeout:** If tasks take longer than `agent_timeout` (default 600s), increase it

---

### No tasks being dispatched

**Check:**
1. Are there tasks in `ready` state? `openclaw-swarm status`
2. Are agents idle? Check tmux windows
3. Are there file conflicts? Running tasks might lock all available files
4. Dependencies unmet? Tasks may be `blocked` waiting on deps

**Force a dispatch:**
```bash
curl -X POST http://localhost:8420/api/dispatch
```

---

### Queue.json corrupted

If `queue.json` gets corrupted (invalid JSON):

```bash
# Restore from backup
cp queue.json.bak queue.json

# Or check for tmp file
ls -la queue.json*
# queue.json.tmp may have the last good write
```

The engine uses atomic writes (tmp + os.replace), so corruption should be rare.

---

### Dashboard shows blank page

1. Check the dist files exist:
   ```bash
   ls src/openclaw_swarm/web/static/dist/
   # Should have: index.html, assets/
   ```

2. Check the server is running:
   ```bash
   curl http://localhost:8420/
   ```

3. If developing the dashboard:
   ```bash
   cd src/openclaw_swarm/web/dashboard
   npm run build  # Rebuild to ../static/dist/
   ```

---

### V1 migration issues

The engine auto-migrates v1 `queue.json` on first load. If migration fails:

```bash
# Explicit migration
openclaw-swarm migrate

# Check backup
ls queue.pre-swarm

# Restore if needed
cp queue.pre-swarm queue.json
```

---

## Debugging

### Verbose logging

```bash
openclaw-swarm run -v
```

Shows debug-level logs including:
- Every LLM call and response
- FSM transitions
- Agent status checks
- File lock evaluations

### Event log inspection

```bash
# Recent events
tail -20 events.jsonl | python -m json.tool

# Filter by type
grep "task_failed" events.jsonl | python -m json.tool

# Count events by type
cat events.jsonl | python -c "
import sys, json, collections
types = collections.Counter()
for line in sys.stdin:
    try: types[json.loads(line)['type']] += 1
    except: pass
for t, n in types.most_common(): print(f'{n:4d} {t}')
"
```

### One-shot debugging

Run a single tick to see what the engine would do:

```bash
openclaw-swarm dispatch
```

### Manual API testing

```bash
# Full state
curl -s http://localhost:8420/api/state | python -m json.tool

# Health check
curl -s http://localhost:8420/api/health | python -m json.tool

# Agent session
curl -s http://localhost:8420/api/agents/research-backend/session | python -m json.tool

# Trigger tick
curl -X POST http://localhost:8420/api/tick

# LLM call history
curl -s http://localhost:8420/api/llm/history | python -m json.tool
```

---

## FAQ

### Can I run multiple swarms on the same machine?

Yes — use different ports and different `queue_file` / `event_log` paths:

```bash
openclaw-swarm run --port 8421 -c /path/to/other/swarm.yaml
```

### Can I use models other than Claude?

Yes — any Anthropic-compatible API works. Set `base_url` to your provider's endpoint. The brain uses the Anthropic SDK's `messages.create()` API.

### What happens if the LLM is down?

- **DISPATCH/HARVEST:** Fall back to deterministic logic (priority-based dispatch, report-file heuristics)
- **TRIAGE/DECOMPOSE/PROBE:** Return `None` → tasks get auto-shelved or no follow-ups generated
- The engine never crashes due to LLM unavailability

### How do I add tasks while the swarm is running?

1. **Edit queue.json directly** (the engine re-reads it each tick)
2. **Use discovery** — drop `DISCOVERED-*.json` files in the `discovered/` directory
3. **Via API** — no add endpoint yet (planned for v0.2)

### How do I stop the swarm?

`Ctrl+C` or kill the process. The engine writes state atomically, so no data loss.

### What's the token cost?

Depends on model and task complexity. Typical per-tick costs:
- DISPATCH: ~2000 tokens
- HARVEST (per task): ~1500 tokens
- TRIAGE: ~1000 tokens
- DECOMPOSE: ~2000 tokens

Monitor via the Brain page or `GET /api/llm/history`.
