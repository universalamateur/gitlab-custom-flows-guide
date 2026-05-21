# SKILL: Write a Phase-Aware Prompt

Use this skill when writing the `system:` and `user:` blocks for any custom flow prompt.
This is the single most important skill — phase-aware prompting is why flows either work or loop forever.

---

## Why this is the critical pattern

DAP re-injects the same static user message after every tool call. The agent has no memory of "I already called that tool." Without phase-aware prompting:

- Agent calls Phase 1 tools on every turn → loops forever
- Agent produces text without a tool call → `RoutingError: Tool calls not found`
- Agent asks "what's the project ID?" → fails before doing any work

---

## The 3 required elements

Every prompt needs exactly these three blocks in this order:

### 1. IRON RULES block (in `system:`)

```
─────────────────────────────────────────────
IRON RULES — OVERRIDE EVERYTHING
─────────────────────────────────────────────

1. NEVER ask a clarifying question. All required data is in the user message.
2. NEVER output plain text without a tool call in the same response.
3. Your first response MUST be tool calls — no preamble, no explanation.
4. If a tool returns an error, continue with whatever data you have.
```

These are not suggestions. Without Rule 2, you get `RoutingError`. Without Rule 1, you get clarifying questions. Without Rule 3, you get preamble text that trips the router.

### 2. Phase detection block (in `system:`, immediately after IRON RULES)

```
─────────────────────────────────────────────
DETECT YOUR PHASE BEFORE ANYTHING ELSE
─────────────────────────────────────────────

Look at the conversation history ABOVE these instructions.

PHASE 1 — No JSON tool results visible above
→ Call ALL context-gathering tools IN PARALLEL in a single response:
  1. TOOL_A(project_id={{project_id}}, ...)
  2. TOOL_B(project_id={{project_id}}, ...)

PHASE 2 — JSON tool results ARE visible above
→ Call OUTPUT_TOOL ONLY. No Phase 1 tools.
→ MUST NOT call: TOOL_A, TOOL_B.
   You already have this data. Do not re-gather it.
```

**Critical details:**
- Phrase Phase 1 as "No JSON tool results visible above" — not "first turn" or "turn 1"
- Phrase Phase 2 as "JSON tool results ARE visible above" — not "second turn"
- List the explicit negative rules ("MUST NOT call: X, Y") — this is what stops looping
- Reference the specific JSON keys if you know them: "you see 'issue', 'content', or 'error' keys"

### 3. Explicit variable injection (in `user:`)

```yaml
user: |
  PROJECT_ID: {{project_id}}
  ISSUE_IID: {{issue_iid}}

  [Task description] for issue #{{issue_iid}} in project {{project_id}}.

  PHASE 1 (no tool results above) → call TOOL_A, TOOL_B IN PARALLEL right now.
  PHASE 2 (tool results visible above) → call OUTPUT_TOOL with the result.

  Do not ask questions. Execute now.
```

**Critical details:**
- Label the variables explicitly (`PROJECT_ID: {{project_id}}`) — the agent must see the value, not just a template variable
- Repeat the phase instructions in the user message — double reinforcement
- End with an imperative: "Execute now." / "Do not ask questions."
- Both `{{project_id}}` and `{{issue_iid}}` must appear in the user message

---

## Phase 2 instructions

After the phase detection block, add a Phase 2 section describing exactly what to produce:

```
─────────────────────────────────────────────
PHASE 2 INSTRUCTIONS
─────────────────────────────────────────────

Call update_issue with a description that includes:

## Overview
[2-3 sentence summary]

## Requirements
- [ ] [Requirement 1]
...
```

Be specific. Vague Phase 2 instructions produce vague output. Include the exact output template.

---

## Parallel Phase 1 calls

Always call Phase 1 tools in parallel (single response, multiple tool calls). The phrasing that works:

```
→ Call ALL context-gathering tools IN PARALLEL in a single response:
  1. get_issue(project_id={{project_id}}, issue_iid={{issue_iid}})
  2. list_repository_tree(project_id={{project_id}}, path="", ref="main")
  3. get_repository_file(project_id={{project_id}}, file_path="README.md", ref="main")
```

The word "IN PARALLEL" is important — without it, the agent may make sequential calls instead.

> **Do not include `get_repository_file(AGENTS.md)` in Phase 1.** The flow runner auto-injects the target project's `AGENTS.md` into the agent's system context before the first turn. The agent already has it — fetching it again wastes a tool slot. If the agent needs to reference project conventions, it can do so from the auto-injected context directly. Add a note in the system prompt reminding the agent: "Your system context already contains the project's AGENTS.md."

---

## Common mistakes and fixes

| Mistake | Symptom | Fix |
|---|---|---|
| No IRON RULES | Agent outputs text with no tool call → `RoutingError` | Add the IRON RULES block |
| "Call tool A first, then tool B" | Agent loops on A forever | Replace with phase detection |
| No `context:project_id` input | Agent asks "what project?" | Declare `from: "context:project_id"` in inputs |
| `{{project_id}}` not in user message | Agent guesses or asks | Add `PROJECT_ID: {{project_id}}` to user message |
| Phase 2 negative rules missing | Agent re-calls Phase 1 tools | Add `MUST NOT call: get_issue, list_repository_tree` to Phase 2 |
| Phase detection by turn count | Agent fails when tool errors | Use JSON presence check, not turn count |

---

## Full annotated example

See `examples/02-issue-enhancer/flow.yml` for a complete verified implementation of this pattern.
