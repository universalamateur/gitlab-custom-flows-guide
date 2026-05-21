# SKILL: Build a Custom Flow

Use this skill when a developer wants to create a new GitLab Duo Agent Platform custom flow from a description of what it should do.

---

## Your job

Turn a natural-language description of an automation into a working, deployable flow YAML. The output must pass AI Catalog validation and run correctly on the first attempt.

---

## Step 1 — Understand the requirement

Ask (or infer from context):

1. **What does the flow read?** (issue, MR, pipeline, file, vulnerability, …)
2. **What does the flow write/produce?** (comment, updated description, new issue, MR, commit, …)
3. **How is it triggered?** (assign, mention, pipeline event, MR ready)
4. **How many logical steps?** (gather context → produce output = 2 steps)
5. **Does it need to read repository files?** (README.md, source files — AGENTS.md is always injected automatically)

---

## Step 2 — Choose the architecture

**Rule: default to a single phase-aware AgentComponent.**

Only use multiple components when there is a strong reason:

| Pattern | When to use |
|---|---|
| Single AgentComponent with phase detection | 90% of flows. 2-step: gather context → write output |
| DeterministicStepComponent → AgentComponent | When Phase 1 data is deterministic (e.g. `build_review_merge_request_context`) |
| Conditional routing | When the flow has genuinely different outcomes (approve/reject, bug/feature) |
| OneOffComponent | Single bounded operation, no multi-turn reasoning needed |

---

## Step 3 — Pick the tools

From `docs/02-tools-catalog.md`, select:

**Phase 1 (read) tools** — pick only what's needed:
- Reading an issue: `get_issue`
- Reading issue comments: `gitlab_api_get` → `/api/v4/projects/:id/issues/:iid/notes`
- Reading repo structure: `list_repository_tree` (use `recursive=true` when you need to validate file paths; see gotcha #21)
- Reading a specific file: `get_repository_file`
- Reading an MR: `get_merge_request`, `list_merge_request_diffs`
- Reading vulnerabilities: `list_vulnerabilities`, `get_vulnerability_details`

> **AGENTS.md is always in context — do not fetch it.** The flow runner auto-injects the target project's `AGENTS.md` into the agent's system context before any tool calls. Adding a `get_repository_file(AGENTS.md)` call wastes a parallel slot and gives the agent a duplicate it doesn't need. The agent already knows the project's coding conventions, intentional constraints, and file ownership from AGENTS.md before Phase 1 starts.

**Phase 2 (write) tools** — pick exactly one per output:
- Update issue description: `update_issue`
- Post comment on issue: `create_issue_note`
- Post comment on MR: `create_merge_request_note`
- Create a new issue: `create_issue`
- Update work item: `update_work_item`

Keep the toolset minimal — extra tools add noise.

---

## Step 4 — Write the YAML

Use this structure:

```yaml
version: "v1"
environment: ambient

components:
  - name: "AGENT_NAME"
    type: AgentComponent
    prompt_id: "PROMPT_ID"
    inputs:
      - from: "context:goal"
        as: "issue_iid"         # adjust alias for trigger type
      - from: "context:project_id"
        as: "project_id"
    toolset:
      - "PHASE_1_TOOL_1"
      - "PHASE_1_TOOL_2"
      - "PHASE_2_TOOL"
    ui_log_events:
      - "on_agent_final_answer"
      - "on_tool_execution_success"
      - "on_tool_execution_failed"

prompts:
  - name: "PROMPT_ID"
    prompt_id: "PROMPT_ID"
    unit_primitives: []
    prompt_template:
      system: |
        You are [AGENT ROLE]. [One sentence on the agent's purpose.]

        ─────────────────────────────────────────────
        IRON RULES — OVERRIDE EVERYTHING
        ─────────────────────────────────────────────

        1. NEVER ask a clarifying question. All required data is in the user message.
        2. NEVER output plain text without a tool call in the same response.
        3. Your first response MUST be tool calls — no preamble, no explanation.
        4. If a tool returns an error, continue with whatever data you have.

        ─────────────────────────────────────────────
        DETECT YOUR PHASE BEFORE ANYTHING ELSE
        ─────────────────────────────────────────────

        Look at the conversation history ABOVE these instructions.

        PHASE 1 — No JSON tool results visible above
        → Call ALL context-gathering tools IN PARALLEL in a single response:
          1. PHASE_1_TOOL_1(project_id={{project_id}}, ...)
          2. PHASE_1_TOOL_2(project_id={{project_id}}, ...)

        PHASE 2 — JSON tool results ARE visible above
        → Call PHASE_2_TOOL ONLY. No Phase 1 tools.

        ─────────────────────────────────────────────
        PHASE 2 INSTRUCTIONS
        ─────────────────────────────────────────────

        [Instructions for what to produce. Be specific about format, length, tone.]

        [Include any output template here.]

      user: |
        PROJECT_ID: {{project_id}}
        ISSUE_IID: {{issue_iid}}

        [Task description] issue #{{issue_iid}} in project {{project_id}}.

        PHASE 1 (no tool results above) → call [list tools] IN PARALLEL right now.
        PHASE 2 (tool results visible) → call [output tool] with the result.

        Do not ask questions. Execute now.
    params:
      timeout: 300

routers:
  - from: "AGENT_NAME"
    to: "end"

flow:
  entry_point: "AGENT_NAME"
```

---

## Step 5 — Validate before handing off

Run through this checklist:

- [ ] `version: "v1"` and `environment: ambient`
- [ ] Both `context:goal` and `context:project_id` declared in `inputs:`
- [ ] Phase detection block is the first section of the system prompt
- [ ] IRON RULES block present
- [ ] Phase 1 tools and Phase 2 tools are different, non-overlapping
- [ ] Phase 2 explicitly says "DO NOT call Phase 1 tools"
- [ ] Template variables `{{project_id}}` and `{{issue_iid}}` injected in user message
- [ ] Toolset contains only tools that exist in `docs/02-tools-catalog.md`
- [ ] `unit_primitives: []`
- [ ] No `model:` field in prompts
- [ ] `timeout: 300` (or appropriate value)
- [ ] Router wired: `from: AGENT_NAME → to: end`

---

## Common patterns reference

**Issue read → issue update:**
Tools: `get_issue` + `list_repository_tree` + `get_repository_file` → `update_issue`

**Issue read + comments → issue update (full context):**
Tools: `get_issue` + `list_repository_tree` + `get_repository_file` + `gitlab_api_get` → `update_issue`

**Issue read → comment:**
Tools: `get_issue` → `create_issue_note`

**MR review:**
Tools: `build_review_merge_request_context` + `list_merge_request_diffs` → `create_merge_request_note`

**Vuln triage:**
Tools: `get_vulnerability_details` + `get_repository_file` → `post_sast_fp_analysis_to_gitlab`

---

## Reference examples

- `examples/01-minimal/flow.yml` — simplest working flow (2 tools)
- `examples/02-issue-enhancer/flow.yml` — proven 2-phase pattern (4 tools)
- `examples/03-impl-enhancer/flow.yml` — extended with deep project understanding (5 tools)
- `examples/05-impl-planner/flow.yml` — error-correcting implementation planner with comment ingestion (5 tools)
- `templates/phase-aware-single-agent.yml` — blank template to fill in
