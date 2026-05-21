# Testing Flows

## Option 1: Duo CLI (fastest iteration)

Test a flow locally without uploading to AI Catalog. No commit needed.

```bash
export GL_PAT=glpat-...

duo run \
  --flow-config .gitlab/duo/flows/my-flow.yml \
  --flow-config-schema-version v1 \
  --gitlab-host https://gitlab.com \
  --project your-group/your-project \
  -g "5"
```

- `-g` is the `context:goal` value (issue IID for assign-triggered flows)
- Watch stdout for tool calls, phase transitions, and errors
- Fix before uploading to AI Catalog — faster than upload → trigger → check log

### What to look for in Duo CLI output

```
[tool_call] get_issue(project_id=12345, issue_iid=5)    ← Phase 1 executing
[tool_result] {"issue": {"iid": 5, "title": "..."}}      ← Phase 1 data
[tool_call] update_issue(project_id=12345, ...)          ← Phase 2 executing ✓

ERROR: RoutingError: Tool calls not found                 ← No tool call in response
ERROR: Tool 'get_issuee' not found                       ← Typo in tool name
```

### Full flag reference

| Flag | Description |
|---|---|
| `--flow-config` | Path to flow YAML file |
| `--flow-config-schema-version v1` | Always `v1` |
| `--gitlab-host` | GitLab instance URL |
| `--project` | `group/project` path |
| `-g` | `context:goal` value (issue IID) |
| `--project-id` | Override project ID (if different from `--project`) |
| `--dry-run` | Parse and validate without executing |

---

## Option 2: AI Catalog upload + trigger

For testing the full production path (real pipeline, real runner).

1. Upload to AI Catalog: **gitlab.com/explore/ai-catalog/flows → New flow**
2. Enable for your group: **Group → Settings → Duo features → Custom flows**
3. Enable for your project: **Project → Settings → Duo features → Enable**
4. Trigger the flow: assign the service account to an issue, or `@service-account-name` in a comment
5. View the job log: **Project → CI/CD → Pipelines → [triggered pipeline] → View job**

### Bump `prompt_id` after changes

When you re-upload the same YAML with fixes, change the `prompt_id` to force AI Catalog to register a new version:

```yaml
# Before fix:
prompt_id: "my_agent_v1"

# After fix:
prompt_id: "my_agent_v2"
```

Simply saving the same `prompt_id` may not register as a new version in some Catalog versions.

---

## Option 3: Duo CLI `--dry-run`

Validates schema and parses the YAML without executing any tool calls:

```bash
duo run \
  --flow-config my-flow.yml \
  --flow-config-schema-version v1 \
  --gitlab-host https://gitlab.com \
  --project your-group/your-project \
  -g "1" \
  --dry-run
```

Good for catching schema errors before a live run.

---

## Reading job logs (AI Catalog / CI path)

Find the pipeline: **Project → CI/CD → Pipelines → [the pipeline triggered by the flow]**

Or via agent sessions: **Project → Duo → Agent Sessions → [session] → View job**

The job log shows the full executor output including:
- Tool calls made
- Tool results (may be truncated for large responses)
- LLM responses
- Error messages and stack traces

### Common log error patterns

| Log message | Meaning |
|---|---|
| `RoutingError: Tool calls not found` | Agent responded with text only, no tool call |
| `403 forbidden to access duo workflow` | PAT belongs to a bot user — use a real human user PAT |
| `Service account is required but was not provided` | Dedicated 18.11+ requires `ai_catalog_item_consumer_id` |
| `Tool 'X' not found` | Tool name typo — check `docs/02-tools-catalog.md` |
| `ValueError: unexpected keyword argument` | Tool option key doesn't match tool schema |
| `timeout` | Increase `params.timeout` (default 180s — try 300s) |

---

## Testing checklist

Before declaring a flow ready:

- [ ] `duo run --dry-run` passes without errors
- [ ] Live `duo run` completes without `RoutingError`
- [ ] Phase 1 tools called IN PARALLEL (check log — they should appear in a single LLM response)
- [ ] Phase 2 calls only the output tool (not Phase 1 tools again)
- [ ] Output is correct and matches the template
- [ ] Test with a minimal issue (sparse description) and a rich issue (long description)
- [ ] Test what happens when a Phase 1 tool returns an error (e.g., AGENTS.md missing)

---

## Test data tips

- Use a dedicated test project that won't confuse real users
- Create 2-3 test issues: one minimal (single sentence), one rich (paragraph), one edge case (empty description)
- After testing, restore original issue descriptions if they were modified by the flow

---
_Last verified: GitLab 19.0 / 2026-05-21. Tool names change between minor versions — re-verify against [`built_in_tool_definitions.rb`](https://gitlab.com/gitlab-org/gitlab/-/blob/master/ee/lib/ai/catalog/built_in_tool_definitions.rb) before relying on `docs/02-tools-catalog.md`._