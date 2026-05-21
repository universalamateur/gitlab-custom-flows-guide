# Triggers and Goal Formats

How a custom flow gets invoked — and what `context:goal` contains for each trigger type.

## Trigger types

| Trigger | Available | `context:goal` format |
|---|---|---|
| **Assign** — assign service account to issue/MR | GA 18.10+ | Issue/MR IID as string, e.g. `"5"` |
| **Mention** — `@service-account` in comment | GA 18.10+ | `Input: <comment_text>\nContext: {Issue IID: <iid>}` |
| **Assign reviewer** — assign SA as MR reviewer | GA 18.10+ | MR IID as string |
| **Pipeline events** — pipeline state changes | Beta, FF required | JSON webhook payload |
| **MR ready** — draft MR marked ready | 19.0, FF required | MR IID as string |

---

## Assign trigger

The simplest and most reliable trigger. Assign the service account user to any issue or MR.

**`context:goal`:** The IID of the issue or MR as a string — e.g. `"5"`.

**`context:project_id`:** The numeric project ID as a string — e.g. `"77029787"`. All built-in tools accept both numeric IDs and URL-encoded paths, so this works transparently. See gotcha #20 in `docs/08-gotchas.md`.

In your flow, always declare the input explicitly:

```yaml
inputs:
  - from: "context:goal"
    as: "issue_iid"
  - from: "context:project_id"
    as: "project_id"
```

And in the user message, inject the values explicitly:

```yaml
user: |
  PROJECT_ID: {{project_id}}
  ISSUE_IID: {{issue_iid}}
```

---

## Mention trigger

Triggered when someone writes `@your-service-account do something` in a comment.

**`context:goal`:**
```
Input: @my-flow-bot please summarize this issue
Context: {Issue IID: 5}
```

Your prompt needs to parse both parts. Example:

```yaml
user: |
  PROJECT_ID: {{project_id}}
  FULL_CONTEXT: {{issue_iid}}

  The FULL_CONTEXT above contains the user's request and the issue IID.
  Extract the IID from "Context: {Issue IID: <number>}" and use it.
```

---

## Pipeline event trigger

> **Requires:** Feature flag `ai_flow_trigger_pipeline_hooks` — not auto-enabled. Request via `#production`: `/chatops run feature set ai_flow_trigger_pipeline_hooks true --group=<group>`

**`context:goal`:** Full webhook payload as JSON. Example:

```json
{
  "object_kind": "pipeline",
  "object_attributes": {
    "id": 123456,
    "iid": 42,
    "status": "failed",
    "ref": "main"
  },
  "project": {
    "id": 789,
    "path_with_namespace": "group/project"
  }
}
```

Your Phase 1 prompt must parse this JSON to extract the pipeline ID and project:

```yaml
system: |
  The goal contains a JSON pipeline webhook payload.
  Extract: object_attributes.id (pipeline ID), project.path_with_namespace.
  Only act on status == "failed" — if status is "success", call create_issue_note
  with "no action needed" and exit.
```

---

## MR ready trigger

> **Requires:** Feature flag `merge_request_ready_flow_trigger` — disabled by default in 19.0.

Fires when a draft MR is marked ready for review. `context:goal` = MR IID.

---

## Dedicated instance trigger (18.11+)

On Dedicated instances running 18.11+, the standard assign/mention trigger may require `ai_catalog_item_consumer_id` to be registered in Admin UI → Settings → AI.

If you get `"Service account is required but was not provided"` when triggering via REST API, use the UI assign/mention path instead — it bypasses this requirement.

---

## Which trigger to use for demos

| Scenario | Best trigger |
|---|---|
| Issue triage or enhancement | **Assign** — predictable, reliable |
| User-initiated chat-like interaction | **Mention** |
| CI/CD automation | **Pipeline events** (with FF) |
| Code review on merge | **MR ready** (with FF) |

For all demos and production use, trigger via **assign or mention in the GitLab UI** — no token setup required.

---
_Last verified: GitLab 19.0 / 2026-05-21. Tool names change between minor versions — re-verify against [`built_in_tool_definitions.rb`](https://gitlab.com/gitlab-org/gitlab/-/blob/master/ee/lib/ai/catalog/built_in_tool_definitions.rb) before relying on `docs/02-tools-catalog.md`._