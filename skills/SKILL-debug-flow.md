# SKILL: Debug a Failing Flow

Use this skill when a custom flow is not working — stuck, erroring, or producing wrong output.

---

## Diagnostic checklist

### Step 1 — Identify the failure mode

| Symptom | Most likely cause |
|---|---|
| `RoutingError: Tool calls not found` | Agent output text without a tool call |
| Agent asked a clarifying question | Missing `context:project_id` input or missing IRON RULES |
| Agent calls Phase 1 tools repeatedly | Phase detection not strong enough |
| Agent calls no tools at all, just outputs text | IRON RULES missing or too weak |
| `403 forbidden to access duo workflow` | PAT is a bot user — must be `user.bot == false` |
| `Service account is required but was not provided` | 18.11+ Dedicated, need `ai_catalog_item_consumer_id` or use UI trigger |
| Flow never triggers | Runner tag wrong — must be `gitlab--duo` (double dash) |
| Flow triggers but uses stale YAML | Config not pushed to default branch, or cache not cleared (5 min) |
| Tools return empty results | Tool name typo — validate against `docs/02-tools-catalog.md` |
| `ValueError` at flow start | Tool option key doesn't match tool's input schema |

---

### Step 2 — Read the job log

The job log (CI pipeline for the flow run) shows:
- Which tools were called
- Whether any tool calls were made
- Error messages from the executor

Find the job at: **Project → CI/CD → Pipelines → [the pipeline triggered by the flow]**

Or via the agent session: **Project → Duo → Agent Sessions → [session] → View job**

---

### Step 3 — Fix by failure mode

#### `RoutingError: Tool calls not found`

The agent produced a text response with no tool call. Fix the prompt:

1. Add or strengthen IRON RULES at the top of the system prompt:
   ```
   IRON RULES — OVERRIDE EVERYTHING:
   1. NEVER output plain text without a tool call in the same response.
   2. Your first response MUST be tool calls — no exceptions, no preamble.
   ```

2. In Phase 2, make the instruction imperative:
   ```
   PHASE 2 → call update_issue NOW with the full description. This is a mandatory tool call.
   ```

3. In the user message, add urgency:
   ```
   Do not ask questions. Do not explain. Execute immediately.
   ```

#### Agent asked a clarifying question

1. Check the `inputs:` block — is `context:project_id` declared?
   ```yaml
   inputs:
     - from: "context:goal"
       as: "issue_iid"
     - from: "context:project_id"   # ← this must be present
       as: "project_id"
   ```

2. Inject values explicitly in the user message:
   ```yaml
   user: |
     PROJECT_ID: {{project_id}}
     ISSUE_IID: {{issue_iid}}
   ```

3. Add rule: `NEVER ask a clarifying question. All required data is in the user message.`

#### Phase 1 tools repeated in Phase 2

Phase detection isn't working — agent doesn't recognize it already ran. Fix:

1. Add explicit negative rules to Phase 2:
   ```
   PHASE 2 — JSON results ARE visible above
   → Call update_issue ONLY.
   → MUST NOT call: get_issue, list_repository_tree, get_repository_file.
      You already have this data. Do not re-gather it.
   ```

2. Make phase 2 conditional on a specific JSON key:
   ```
   PHASE 2 — You see JSON with an "issue" key or "content" key above
   ```

#### Flow succeeds but output is wrong

1. Check the tool options — is a tool option overriding what the agent intends?
2. Check Phase 2 instructions — are they specific enough about the output format?
3. Check template variables — are `{{project_id}}` and `{{issue_iid}}` populated correctly?

---

### Step 4 — Version bump after fixing

When updating a flow in AI Catalog, change the `prompt_id` to force the catalog to register a new version:

```yaml
# Before:
prompt_id: "my_agent_v1"

# After fix:
prompt_id: "my_agent_v2"   # bumped — forces new catalog version
```

Simply saving the same YAML with the same `prompt_id` may not register as a new version.

---

### Step 5 — Test with Duo CLI before re-uploading

```bash
export GL_PAT=glpat-...

duo run \
  --flow-config .gitlab/duo/flows/my-flow.yml \
  --flow-config-schema-version v1 \
  --gitlab-host https://gitlab.com \
  --project your-group/your-project \
  -g "5"
```

Watch stdout for tool calls, phases, and errors. Fix before uploading to AI Catalog.

---

## Less common issues

**Flow not reading AGENTS.md / README.md:** These files must exist on the `main` branch (or whatever ref you specify). Try `ref: "main"` explicitly.

**`timeout` errors:** Increase `params.timeout` — default is 180s. Complex flows with many tool calls may need 300s.

**MCP tools not loading:** Check if `.gitlab/duo/mcp.json` exists on the default branch. If using credentials, see `docs/06-mcp-integration.md` — most credential patterns are currently broken.

**Flow runs but service account doesn't have permissions:** The service account needs Developer+ role on the project where it's triggering. Check **Project → Members**.
