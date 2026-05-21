# Phase-Aware Prompting

The single most important pattern for building reliable multi-step flows.

## The problem: static prompt re-injection

DAP re-injects the **same static user prompt** after every tool call. A naive sequential prompt fails because the agent sees identical instructions on every turn and cannot tell which step it has completed.

```
Turn 1: [system] [user: "first call get_issue, then update_issue"] → agent calls get_issue ✓
Turn 2: [system] [tool result] [user: "first call get_issue, then update_issue"] → agent calls get_issue AGAIN ✗
```

This causes:
- Infinite repeated tool calls
- `RoutingError: Tool calls not found` (agent outputs planning text instead of a tool call)
- Flow timeout without producing any output

## The solution: phase-aware prompting

Teach the agent to detect its phase by checking whether JSON tool results are visible above in the conversation history.

```yaml
system: |
  ## DETECT YOUR PHASE

  Look at the conversation history above these instructions.

  PHASE 1 — No JSON tool results visible above
  → Call these tools IN PARALLEL in a single response:
    1. get_issue(project_id={{project_id}}, issue_iid={{issue_iid}})
    2. list_repository_tree(project_id={{project_id}}, path="", ref="main")

  PHASE 2 — JSON tool results ARE visible above
  → Call update_issue ONLY with the full output.
  → DO NOT call get_issue or list_repository_tree again.
```

## The three required elements

### 1. Phase detection block (start of system prompt)

Put phase detection **before** any other instructions. The agent reads from the top; instructions buried after a long preamble get de-prioritized.

```yaml
system: |
  You are [AGENT ROLE].

  ─────────────────────────────────────────────
  DETECT YOUR PHASE BEFORE ANYTHING ELSE
  ─────────────────────────────────────────────

  Check conversation history above for JSON tool results.

  PHASE 1 — No results visible → gather context
  PHASE 2 — Results visible → produce output
```

### 2. IRON RULES block

Explicitly forbid text-only responses. Without this, the agent may "think out loud" and trigger `RoutingError`.

```yaml
  ─────────────────────────────────────────────
  IRON RULES — OVERRIDE EVERYTHING
  ─────────────────────────────────────────────

  1. NEVER ask a clarifying question. Ever.
  2. NEVER output plain text without a tool call in the same response.
  3. Your first response MUST be tool calls — no preamble.
  4. In Phase 2, call ONLY the output tool. No Phase 1 tools.
  5. If a tool returns an error, continue with whatever data you have.
```

### 3. Explicit variables in user message

Inject `project_id` and the goal value directly into the user message as labeled strings. This ensures the agent sees them even if the `inputs` binding doesn't populate correctly.

```yaml
user: |
  PROJECT_ID: {{project_id}}
  ISSUE_IID: {{issue_iid}}

  [Task description]

  PHASE 1 (no results above) → call [tools] now.
  PHASE 2 (results visible) → call [output tool] now.

  Execute immediately.
```

## Parallel tool calls in Phase 1

Always call all context-gathering tools in a single response. This minimizes the number of turns and reduces the chance of mid-flow confusion.

```yaml
PHASE 1 → Call ALL THREE tools IN PARALLEL:
  1. get_issue(project_id={{project_id}}, issue_iid={{issue_iid}})
  2. list_repository_tree(project_id={{project_id}}, path="", ref="main")
  3. get_repository_file(project_id={{project_id}}, file_path="README.md", ref="main")
```

> **AGENTS.md is already loaded — never fetch it in Phase 1.** The flow runner auto-injects the target project's `AGENTS.md` into the agent's system context before any tool call runs. The agent can reference project conventions, forbidden patterns, and file constraints from that auto-injected context without spending a tool slot on it.

## More than two phases

For flows needing 3+ steps, detect each phase by looking for a specific key in the tool results:

```yaml
system: |
  PHASE 1 — No JSON visible above
  → Call get_issue and list_repository_tree

  PHASE 2 — JSON visible but no key "plan" above
  → Call create_issue_note with a draft plan

  PHASE 3 — Key "plan" visible in results above
  → Call update_issue with the final output
```

## What doesn't work

| Pattern | Why it fails |
|---|---|
| `"First do X, then Y, then Z"` | Agent restarts at step 1 every turn |
| `"Use the ReAct pattern: Thought/Action/Observation"` | Agent outputs Thought text without tool call → RoutingError |
| `"Gather all relevant context"` | Agent calls unpredictable tools, may loop |
| Multi-agent chain without phase detection on each component | Second agent re-gathers Phase 1 data |

## Verified metrics

Timing and tool counts scale with the number of Phase 1 tools and the size of the target repo. Two reference points:

**Issue Enhancer (4 Phase 1 tools, small repo):**

| Metric | Value |
|---|---|
| LLM calls | 3 (Phase 1 + tool wait + Phase 2) |
| Tool calls | 5 (4 parallel Phase 1 + 1 Phase 2) |
| Duration | ~35 seconds |
| Cost | ~1.5 GitLab credits |

**Implementation Planner (5 Phase 1 tools, ~50-file repo with `recursive=true` tree):**

| Metric | Value |
|---|---|
| Tool calls | 11 (5 parallel Phase 1 + pagination + 1 Phase 2) |
| Duration | ~2 minutes |

> **Note:** `list_repository_tree(recursive=true)` on larger repos triggers pagination, adding extra tool call turns. See gotcha #21 in `docs/08-gotchas.md`. Budget `timeout: 300` for flows that use recursive tree listing.

## Full working examples

- `examples/02-issue-enhancer/flow.yml` — reference 2-phase pattern (4 tools, simple)
- `examples/05-impl-planner/flow.yml` — 5-tool pattern with error correction and comment ingestion

---
_Last verified: GitLab 19.0 / 2026-05-21. Tool names change between minor versions — re-verify against [`built_in_tool_definitions.rb`](https://gitlab.com/gitlab-org/gitlab/-/blob/master/ee/lib/ai/catalog/built_in_tool_definitions.rb) before relying on `docs/02-tools-catalog.md`._