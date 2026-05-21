# Quick Start — Working Flow in 10 Minutes

## Prerequisites

- GitLab 18.10+ (Dedicated or SaaS)
- Maintainer or Owner role on the target group
- A service account (the flow's identity) — or create one: **Settings → Access Tokens → Create project access token** with `api` scope, Maintainer role
- `duo` CLI installed: `npm install -g @gitlab-org/duo-cli`

## Step 1 — Create the flow file

In your project, create `.gitlab/duo/flows/my-flow.yml`:

```yaml
version: "v1"
environment: ambient

components:
  - name: "my_agent"
    type: AgentComponent
    prompt_id: "my_prompt"
    inputs:
      - from: "context:goal"
        as: "issue_iid"
      - from: "context:project_id"
        as: "project_id"
    toolset:
      - "get_issue"
      - "create_issue_note"
    ui_log_events:
      - "on_agent_final_answer"
      - "on_tool_execution_success"
      - "on_tool_execution_failed"

prompts:
  - name: "my_prompt"
    prompt_id: "my_prompt"
    unit_primitives: []
    prompt_template:
      system: |
        You are a helpful assistant. Read the issue and post a brief summary comment.

        ## Phase Detection

        PHASE 1 — No JSON results visible above
        → Call get_issue(project_id={{project_id}}, issue_iid={{issue_iid}})

        PHASE 2 — JSON results visible above
        → Call create_issue_note with a 2-3 sentence summary of the issue.
        → DO NOT call get_issue again.

        Every response MUST be a tool call. Never output plain text only.

      user: |
        PROJECT_ID: {{project_id}}
        ISSUE_IID: {{issue_iid}}

        Summarize issue #{{issue_iid}} in project {{project_id}}.

        No tool results above → call get_issue now.
        Tool results visible → call create_issue_note now.

        Execute immediately.
    params:
      timeout: 180

routers:
  - from: "my_agent"
    to: "end"

flow:
  entry_point: "my_agent"
```

Commit to the **default branch** (agent-config is only read from default branch).

## Step 2 — Test locally

```bash
# Set your PAT (must be a real user, not a bot/service account)
export GL_PAT=glpat-...

# Dry run against a real issue
duo run \
  --flow-config .gitlab/duo/flows/my-flow.yml \
  --flow-config-schema-version v1 \
  --gitlab-host https://gitlab.com \
  --project your-group/your-project \
  -g "3"
```

Watch for `RoutingError: Tool calls not found` — that means the agent returned text without a tool call. Fix: strengthen the phase-detection instructions (see `docs/03-phase-aware-prompting.md`).

## Step 3 — Upload to AI Catalog

1. Go to **gitlab.com/explore/ai-catalog/flows** → **New flow**
2. Paste your YAML starting from `version: "v1"` (skip comment lines above it)
3. Set visibility: **Private** (recommended during development)
4. Save → copy the flow ID

## Step 4 — Enable on your group

**Settings → Duo features → Custom flows** → enable the flow for your group (requires Owner role).

## Step 5 — Trigger

Assign the service account to an issue. The flow fires automatically.

Or via the UI: **Issues → assign** the service account user to the issue.

---

## Common first-run failures

| Error | Cause | Fix |
|---|---|---|
| `RoutingError: Tool calls not found` | Agent output text without a tool call | Add IRON RULES — see `docs/03-phase-aware-prompting.md` |
| `403 forbidden to access duo workflow` | PAT belongs to a bot user | Use a real-user PAT (`user.bot == false`) |
| `agent asked a clarifying question` | Missing `project_id` input or weak rules | Add `context:project_id` input + add rule "NEVER ask questions" |
| Flow doesn't trigger | Runner tag wrong | Must be `gitlab--duo` (double dash) |
| Flow uses old version after edit | Config cached from default branch | Push edit to default branch and wait ~5 min for cache |

---
_Last verified: GitLab 19.0 / 2026-05-21. Tool names change between minor versions — re-verify against [`built_in_tool_definitions.rb`](https://gitlab.com/gitlab-org/gitlab/-/blob/master/ee/lib/ai/catalog/built_in_tool_definitions.rb) before relying on `docs/02-tools-catalog.md`._