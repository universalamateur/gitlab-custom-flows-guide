# SKILL: Pick the Right Tools

Use this skill when choosing which tools to include in a flow's `toolset:`.

---

## Your job

Given a description of what the flow reads and writes, return the minimal correct toolset with no extras.

---

## Decision table

### What does it read?

| Read target | Tool(s) |
|---|---|
| A single issue | `get_issue` |
| All issues in a project | `list_work_items` |
| An MR and its diffs | `get_merge_request` + `list_merge_request_diffs` |
| An MR (context-enriched, for code review) | `build_review_merge_request_context` |
| A vulnerability | `get_vulnerability_details` |
| All vulnerabilities | `list_vulnerabilities` |
| Repository file tree | `list_repository_tree` |
| A specific file | `get_repository_file` |
| Issue comments | `gitlab_api_get` → `/api/v4/projects/:id/issues/:iid/notes` |
| Any GitLab REST GET endpoint | `gitlab_api_get` |
| Any GraphQL read query | `gitlab_graphql` |
| An epic | `get_epic` |
| A work item | `get_work_item` |

### What does it write?

| Write target | Tool |
|---|---|
| Update issue description or title | `update_issue` |
| Post comment on issue | `create_issue_note` |
| Post comment on MR | `create_merge_request_note` |
| Create a new issue | `create_issue` |
| Create a new MR | `create_merge_request` |
| Update a work item | `update_work_item` |
| Post SAST false-positive analysis | `post_sast_fp_analysis_to_gitlab` |

---

## Rules

1. **Minimum toolset.** Only include tools the agent will actually call. Extra tools add noise and can confuse phase detection.

2. **Phase 1 tools ≠ Phase 2 tools.** Never put the same tool in both phases — that's the most common cause of Phase 1 repetition in Phase 2.

3. **`gitlab_api_get` is read-only.** It covers any GET endpoint but cannot POST/PATCH/DELETE.

4. **`gitlab_graphql` is read-only.** Cannot execute mutations.

5. **MCP tools are NOT in the toolset.** They auto-load from `.gitlab/duo/mcp.json`.

6. **Validate names against the catalog.** Tool names change without notice. Always cross-check against `docs/02-tools-catalog.md` before using. The authoritative source is `ee/lib/ai/catalog/built_in_tool_definitions.rb`.

---

## Common toolsets

**Issue read → comment:**
```yaml
toolset:
  - "get_issue"
  - "create_issue_note"
```

**Issue read → update description (with repo context):**
```yaml
toolset:
  - "get_issue"
  - "list_repository_tree"
  - "get_repository_file"
  - "update_issue"
```

**MR code review:**
```yaml
toolset:
  - "build_review_merge_request_context"
  - "list_merge_request_diffs"
  - "create_merge_request_note"
```

**Vulnerability triage:**
```yaml
toolset:
  - "list_vulnerabilities"
  - "get_vulnerability_details"
  - "get_repository_file"
  - "post_sast_fp_analysis_to_gitlab"
```

**Issue read + comments → update:**
```yaml
toolset:
  - "get_issue"
  - "gitlab_api_get"
  - "update_issue"
```

---

## Tool options (override LLM params)

Add `tool_options:` to the component to force specific values regardless of what the LLM passes:

```yaml
components:
  - name: "mr_reviewer"
    type: AgentComponent
    prompt_id: "mr_reviewer_v1"
    tool_options:
      "create_merge_request_note":
        internal: true    # post as internal note (not visible to external users)
    toolset:
      - "create_merge_request_note"
```

Tool options override the LLM's param values silently. Use for fixed values you never want the agent to change.
