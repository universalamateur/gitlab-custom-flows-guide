# Example 02: Issue Enhancer

The canonical 2-phase pattern. This is the proven reference implementation — verified running at v1.10.0 on GitLab 18.9.

**Measured performance:** ~35s, 3 LLM calls, 5 tool calls, ~20,220 tokens, $0.079, 1.5 credits

## What it does

Triggered when assigned to an issue. Reads the issue + repository context (AGENTS.md, README.md, tree), then rewrites the issue description as a structured AI-ready specification.

## Architecture

```
trigger (assign) → AgentComponent
  Phase 1 (parallel): get_issue + list_repository_tree + get_repository_file(AGENTS.md) + get_repository_file(README.md)
  Phase 2: update_issue
→ end
```

## Why this pattern works

1. **Parallel Phase 1 calls** — all 4 reads in a single LLM response = 1 round trip
2. **Phase detection by JSON presence** — agent looks for JSON keys in history, not turn count
3. **Explicit negative rules in Phase 2** — "MUST NOT call get_issue again" prevents Phase 1 repetition
4. **Template variables injected in user message** — `{{project_id}}` and `{{issue_iid}}` both labeled explicitly

## Testing

Upload to AI Catalog, enable on your group, then assign the service account to an issue with a brief, vague description. Check the job log to confirm Phase 1 parallel calls and Phase 2 update.

See `docs/07-testing.md` for the full path.

## Common failures

| Symptom | Fix |
|---|---|
| Agent asks "what project?" | Add `context:project_id` input, inject `{{project_id}}` in user message |
| Agent calls get_issue twice | Add explicit `MUST NOT call: get_issue` rule in Phase 2 block |
| `RoutingError: Tool calls not found` | Agent produced text without tool call — add/strengthen IRON RULES |
| Issue updated but description is empty | Check `update_issue` call — confirm `description` param is populated |
