# Undocumented Gotchas

Production failures and non-obvious behaviors collected from field experiments, Slack, and the AI Catalog beta. None of these are in the public docs.

---

## Prompting gotchas

### 1. Static prompt re-injection breaks naive sequencing

DAP re-injects the same user prompt after every tool call. Agents cannot count turns. Any prompt that says "first call A, then B, then C" will loop on A forever.

**Fix:** Phase-aware prompting. See `docs/03-phase-aware-prompting.md`.

### 2. Agent asks clarifying questions instead of calling tools

Agent outputs text like "Could you please provide the project ID?" and makes zero tool calls. This trips `RoutingError: Tool calls not found`.

**Causes:**
- `context:project_id` input not declared in `inputs:` block
- No explicit IRON RULES forbidding text-only output
- Template variables not injected in the user message

**Fix:** Add `context:project_id` input, add IRON RULES, inject `{{project_id}}` and `{{issue_iid}}` explicitly in the user message as labeled strings.

### 3. Agent repeats Phase 1 tools in Phase 2

Phase detection logic not strong enough. Agent sees JSON results but still calls `get_issue` again.

**Fix:** Add explicit negative rules in Phase 2: `DO NOT call get_issue, list_repository_tree, or get_repository_file. These are Phase 1 tools and you already have that data.`

---

## Schema gotchas

### 4. `placeholder: history` is auto-added

The spec says the `history` placeholder is automatically injected. Including it explicitly is harmless. Omitting it is fine. This was required in earlier Beta versions; it's no longer needed.

### 5. `model:` in prompts is silently ignored

The `model:` field is documented as deprecated but doesn't produce an error — it just does nothing. Model selection is controlled by group/instance settings, not the flow YAML.

### 6. `response_schema_id` is not supported in custom flows

Only available for internal foundational flows. Using it in an AI Catalog flow will fail validation or be silently ignored.

### 7. `environment: chat` crashes

Only `environment: ambient` is supported for custom flows. `chat` and `chat-partial` are for internal flows only.

### 8. AI Catalog rejects comment lines above `version:`

When pasting YAML into the AI Catalog editor, start from `version: "v1"`. Comment lines above it (`# My flow name`) cause a parse error in some versions.

---

## Tool gotchas

### 9. Tool names changed during Beta — flows break silently

`list_issues` was renamed to `list_work_items` in a minor release. Flows using the old name produced zero results without any error. No stability contract exists for tool names.

**Fix:** Always validate tool names against the source: `ee/lib/ai/catalog/built_in_tool_definitions.rb`.

### 10. `create_work_item` cannot link to a parent

The GraphQL `addWorkItemLink` mutation is not exposed as a writable tool. Work items created by flows are orphaned (not linked to a parent epic or issue).

**Workaround:** Include `"Sub-task of #<parent_iid>"` in the description.

### 11. `create_merge_request_note` forbids quick actions

The tool definition explicitly blocks quick actions (e.g. `/assign`, `/close`, `/label`). `create_issue_note` does NOT have this restriction — you can use quick actions on issues.

### 12. `gitlab_graphql` is read-only

Cannot execute any mutation. `addWorkItemLink`, `workItemUpdate`, `vulnerabilityConfirm` — none of these work via `gitlab_graphql`.

---

## Auth and permissions gotchas

### 13. Bot PATs are always rejected with 403

Any PAT that belongs to a bot user (`user.bot == true`) — including Project Access Tokens, Group-managed Service Accounts, and Composite Identity Service Accounts — is rejected with:

```text
forbidden to access duo workflow
```

The triggering PAT must be a real human user (`user.bot == false`). The user does NOT need a personal Duo Pro seat, but the namespace must have GitLab Credits.

### 14. Dedicated 18.11+ returns `"Service account is required but was not provided"`

An admin-level change in 18.11 removed the instance-wide service account fallback. REST API triggers with a plain user PAT now fail on Dedicated 18.11+.

**Fix (demo path):** Trigger via UI — assign the service account to an issue or mention it in a comment. This bypasses the REST API gate.

**Fix (production path):** Register an AI Catalog item-consumer in Admin UI → Settings → AI, pass the consumer ID as `ai_catalog_item_consumer_id` in the request body.

---

## Infrastructure gotchas

### 15. Runner tag is `gitlab--duo` (double dash)

The runner that handles custom flows must be tagged `gitlab--duo` — two dashes between `gitlab` and `duo`. A single dash (`gitlab-duo`) won't match. This is the #1 live-demo footgun.

### 16. Flow config is only read from the default branch

Editing `.gitlab/duo/flows/my-flow.yml` on a feature branch does nothing. The executor always reads from the project's default branch. Wait ~5 minutes after pushing for the cache to clear.

### 17. Pipeline event trigger FF not auto-enabled

`ai_flow_trigger_pipeline_hooks` must be explicitly enabled per group via ChatOps or Admin. It is not on by default even on groups where custom flows are enabled.

### 18. `${VAR}` interpolation in `mcp.json` doesn't work in flow context

The `${CI_VARIABLE_NAME}` expansion that works in `.gitlab-ci.yml` does NOT work in `.gitlab/duo/mcp.json` when the flow runner processes it. Credentials cannot be injected this way.

See `docs/06-mcp-integration.md` for the full MCP credential-injection situation.

### 19. Flows can be enabled at project or group level

Before 18.10, only instance admins could enable flows. From 18.10, Owners can enable flows for their group. As of 19.0, flows can also be enabled directly at the **project level** via **Project → Automate → Flows → [flow] → Enable**. You do not need to enable at the top-level group first.

### 20. `context:project_id` is a numeric ID, not a path

`docs/01-schema-reference.md` describes `context:project_id` as `"Full project path, e.g. group/subgroup/project"`. In practice, the runtime passes the **numeric project ID** (e.g. `"77029787"`). This works fine because all built-in tools (`get_issue`, `list_repository_tree`, etc.) accept both numeric IDs and URL-encoded paths. However, if you construct REST API URLs manually via `gitlab_api_get`, both formats work: `/api/v4/projects/77029787/issues/9` and `/api/v4/projects/group%2Fsubgroup%2Fproject/issues/9`.

**Tip:** Don't assume the format. Write prompts that work with either.

### 21. `list_repository_tree` with `recursive=true` may paginate silently

When using `list_repository_tree(recursive=true)` on a large repo, the tool may return paginated results. Each page consumes an additional tool call turn. On a repo with ~50 files, this added 3 extra tool calls and ~30 seconds of latency beyond the initial parallel batch.

**Impact:** Your flow won't break, but timing estimates based on small repos will be wrong for large ones. Budget extra time in `params.timeout` if using recursive tree on repos with 100+ files.

### 22. The flow runner auto-loads the target project's `AGENTS.md`

The DAP executor automatically discovers and injects `AGENTS.md` from the target project's workspace as system context. If your flow also calls `get_repository_file(file_path="AGENTS.md")`, the agent sees the file twice — once from the runner's system context injection, once from the tool result. This is harmless (the content is identical) but worth knowing: you can skip the `get_repository_file` call for `AGENTS.md` if you only need the agent to follow project conventions, since the runner already provides it.

### 23. Service account name comes from the flow name

When you publish a flow to the AI Catalog, GitLab automatically creates a service account whose name matches the flow name. This service account becomes the git author for any commits the flow creates (visible as `gitAuthorName` in the job log). Choose a clear, descriptive flow name — it will appear in commit history and issue activity.

### 24. Disabled flows stay visible (non-executable)

Disabling a flow moves it to the "Managed" tab but doesn't delete it or make it invisible to group members. "Cannot convert public flow to private after it has been enabled" — once public+enabled, it stays public.

---
_Last verified: GitLab 19.1 / 2026-05-21. Tool names change between minor versions — re-verify against [`built_in_tool_definitions.rb`](https://gitlab.com/gitlab-org/gitlab/-/blob/master/ee/lib/ai/catalog/built_in_tool_definitions.rb) before relying on `docs/02-tools-catalog.md`._