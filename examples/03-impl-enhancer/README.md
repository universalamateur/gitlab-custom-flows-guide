# Example 03: Implementation Enhancer

Extended version of the Issue Enhancer that adds `gitlab_api_get` for fetching issue comments
and produces a full file-level implementation plan grounded in the actual repository structure.

## What it does

Triggered when assigned to an issue. Reads the issue + comments + repository structure,
then rewrites the description as a detailed implementation plan naming the exact files to
create/modify with step-by-step instructions.

## Architecture

```
trigger (assign) → AgentComponent
  Phase 1 (parallel): get_issue + list_repository_tree + get_repository_file(AGENTS.md)
                    + get_repository_file(README.md) + gitlab_api_get(issue notes)
  Phase 2: update_issue
→ end
```

## Key difference from Example 02

Adds `gitlab_api_get` to pull existing issue comments. This surfaces context that's often
in discussion threads but not in the issue description — requirements clarifications,
rejected approaches, stakeholder asks.

```yaml
5. gitlab_api_get(url="/api/v4/projects/{{project_id}}/issues/{{issue_iid}}/notes")
```

`gitlab_api_get` works for any GitLab REST API GET endpoint — no MCP setup needed.

## When to use vs. Example 02

| Use Example 02 | Use Example 03 |
|---|---|
| Issue has clear enough context | Issue has important discussion in comments |
| Fast turnaround is priority | Deep research before producing output |
| Simple issue types | Complex feature requests or refactors |

## Extending this pattern

To read specific source files (not just the tree), add `get_repository_file` calls for
known paths in Phase 1:

```yaml
6. get_repository_file(project_id={{project_id}}, file_path="src/main.rb", ref="main")
```

Keep Phase 1 under ~6 parallel calls to avoid token budget issues on large repos.
