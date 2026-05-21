# Example 05 — Issue Implementation Planner

Reads an issue, the full repository context, and all issue comments, then rewrites the issue as a fully self-contained implementation plan that a coding agent can execute without asking a single question.

## What makes this different from the Issue Enhancer (example 02)

| Feature | Issue Enhancer (02) | Impl Planner (05) |
|---|---|---|
| Phase 1 tools | 4 (get_issue, tree, README, AGENTS.md) | 4 (get_issue, tree, README, issue comments) |
| Tree listing | flat (`recursive` not set) | `recursive=true` for full path validation |
| Error correction | No | Yes — identifies wrong paths, impossible constraints |
| Comment ingestion | No | Yes — folds clarifications into the plan |
| Output structure | Generic enhancement template | Structured implementation plan with steps, files, and code snippets |
| Original preserved | No | Yes — in a collapsible `<details>` block |

## Architecture

Single phase-aware `AgentComponent` with 2 phases:

- **Phase 1:** 5 parallel tool calls gather issue, repo tree, README, AGENTS.md, and issue comments
- **Phase 2:** 1 `update_issue` call rewrites the description

## Tools

| Tool | Phase | Purpose |
|---|---|---|
| `get_issue` | 1 | Read original issue title and description |
| `list_repository_tree` | 1 | Full recursive repo structure for file path validation |
| `get_repository_file` (README.md) | 1 | Project purpose and conventions |
| `gitlab_api_get` | 1 | Issue comments (clarifications, corrections) |
| `update_issue` | 2 | Rewrite the issue description |

> **AGENTS.md is not fetched explicitly.** The flow runner auto-injects the target project's `AGENTS.md` into the agent's system context before the first turn. Fetching it again via `get_repository_file` wastes a tool slot and duplicates data the agent already has.

## Trigger

Assign the service account to an issue.

## Verified production run

Tested on a Flask e-commerce project with ~50 files:

| Metric | Value |
|---|---|
| Tool calls | 11 (4 parallel Phase 1 + pagination reads + 1 Phase 2) |
| Duration | ~2 minutes |
| Result | 6-step implementation plan with code snippets, test file, acceptance criteria |

The agent correctly identified that `AGENTS.md` forbade touching intentional demo vulnerabilities and scoped the plan to real issues only.

## Lessons learned

1. `recursive=true` on `list_repository_tree` adds pagination turns on repos with 50+ files — budget extra time in `timeout`.
2. The flow runner auto-loads `AGENTS.md` as system context, so the agent sees it twice (runner injection + tool result). Harmless but worth knowing.
3. `gitlab_api_get` for issue notes is essential when comments contain corrections or scope changes that aren't in the original description.
