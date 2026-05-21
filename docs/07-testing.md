# Testing Flows

## Primary path: AI Catalog upload + trigger

1. Upload to AI Catalog: **gitlab.com/explore/ai-catalog/flows → New flow**
2. Paste your YAML starting from `version: "v1"` (no comment lines above it)
3. Set visibility: **Private** (recommended during development)
4. Enable for your group: **Group → Settings → Duo features → Custom flows**
5. Trigger: assign the service account to an issue, or `@service-account-name` in a comment
6. View the job log: **Project → CI/CD → Pipelines → [triggered pipeline] → View job**

The job log shows the full executor output — tool calls, tool results, LLM responses, and errors.

### Bump `prompt_id` after changes

When you re-upload a fixed YAML, change the `prompt_id` to force AI Catalog to register a new version:

```yaml
# Before fix:
prompt_id: "my_agent_v1"

# After fix:
prompt_id: "my_agent_v2"
```

Saving the same `prompt_id` may not register as a new version in some Catalog versions.

---

## Reading job logs

Find the pipeline: **Project → CI/CD → Pipelines → [the pipeline triggered by the flow]**

Or via agent sessions: **Project → Duo → Agent Sessions → [session] → View job**

### Common log error patterns

| Log message | Meaning |
|---|---|
| `RoutingError: Tool calls not found` | Agent responded with text only, no tool call |
| `Service account is required but was not provided` | Dedicated 18.11+ — contact your admin to register an AI Catalog item consumer |
| `Tool 'X' not found` | Tool name typo — check `docs/02-tools-catalog.md` |
| `ValueError: unexpected keyword argument` | Tool option key doesn't match tool schema |
| `timeout` | Increase `params.timeout` (default 180s — try 300s) |

---

## Testing checklist

Before declaring a flow ready:

- [ ] Flow uploaded to AI Catalog and enabled on the group
- [ ] Flow triggered via assign/mention — pipeline appears in CI/CD → Pipelines
- [ ] Job log shows Phase 1 tool calls (no `RoutingError`)
- [ ] Phase 1 tools called in parallel (single LLM response, multiple tool calls)
- [ ] Phase 2 calls only the output tool (Phase 1 tools not repeated)
- [ ] Output is correct and matches the expected format
- [ ] Tested with a minimal issue (sparse description) and a rich issue (long description)
- [ ] Tested when a Phase 1 tool returns an error (e.g., AGENTS.md missing from the repo)

---

## Test data tips

- Use a dedicated test project that won't confuse real users
- Create 2-3 test issues: one minimal (single sentence), one rich (paragraph), one edge case (empty description)
- After testing, restore original issue descriptions if they were modified by the flow

---
_Last verified: GitLab 19.0 / 2026-05-21. Tool names change between minor versions — re-verify against [`built_in_tool_definitions.rb`](https://gitlab.com/gitlab-org/gitlab/-/blob/master/ee/lib/ai/catalog/built_in_tool_definitions.rb) before relying on `docs/02-tools-catalog.md`._
