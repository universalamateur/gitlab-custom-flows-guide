# Schema Reference — Flow YAML v1

> **Canonical source:** [`ai-assist/docs/flow_registry/v1.md`](https://gitlab.com/gitlab-org/modelops/applied-ml/code-suggestions/ai-assist/-/blob/main/docs/flow_registry/v1.md)

## Top-level structure

```yaml
version: "v1"          # Required. Always "v1".
environment: ambient   # Required. Only "ambient" is allowed for custom flows.

components: [...]      # Required. List of components.
routers: [...]         # Required. Routing between components.
flow:
  entry_point: "name"  # Required. Name of the first component.

prompts: [...]         # Optional. Inline prompt definitions.
```

**Unsupported top-level fields in custom flows:**
- `name`, `description`, `product_group` — rejected by the AI Catalog validator

---

## AgentComponent

The primary building block. Uses an LLM for multi-turn reasoning and tool calling.

```yaml
- name: "my_agent"                       # Required. Unique. No ":" or "." chars.
  type: AgentComponent                   # Required.
  prompt_id: "my_prompt"                 # Required. References a prompt by ID.
  prompt_version: null                   # Optional. Null/omitted = use local prompt.
                                         #   "^1.0.0" = load from AI Gateway registry.
  inputs:                                # Optional. Default: ["context:goal"]
    - from: "context:goal"
      as: "issue_iid"
    - from: "context:project_id"
      as: "project_id"
    - from: "context:other_component.final_answer"
      as: "previous_result"
      optional: true                     # Won't error if missing
  toolset:                               # Optional. Default: empty.
    - "get_issue"                        # Simple string
    - "create_merge_request_note":       # Object with tool options
        internal: true                   # Forced value — LLM cannot override
  ui_log_events:                         # Optional.
    - "on_agent_final_answer"
    - "on_tool_execution_success"
    - "on_tool_execution_failed"
    - "on_tool_approval_request"         # Needed if require_tool_approval: true
  require_tool_approval: false           # Optional. Pause for human approval.
  pre_approved_tools: ["read_file"]      # Optional. Skip approval for these.
  model_size_preference: "small"         # Optional. "small" or "large".
  description: "What this agent does"   # Required only when used as sub-agent.
```

**Outputs produced automatically:**
- `context:{name}.final_answer` — agent's final response
- `conversation_history:{name}` — full message history

**Not supported in custom flows:**
- `response_schema_id`, `response_schema_version` — use only in internal flows
- `subagents` / `max_delegations` — supervisor mode is experimental only

---

## OneOffComponent

Single-round tool generation with built-in retry. No multi-turn reasoning.

```yaml
- name: "file_reader"
  type: OneOffComponent
  prompt_id: "read_prompt"
  inputs:
    - from: "context:goal"
      as: "target"
  toolset:
    - "read_file"
    - "list_dir"
  max_correction_attempts: 3            # Optional. Default: 3.
  ui_log_events:
    - "on_tool_call_input"
    - "on_tool_execution_success"
    - "on_tool_execution_failed"
    - "on_agent_reasoning"
```

**Outputs:**
- `context:{name}.tool_responses`
- `context:{name}.execution_result` — `"success"` or `"failed"`

---

## DeterministicStepComponent

Executes exactly one tool with predetermined arguments. No AI.

```yaml
- name: "get_mr_context"
  type: DeterministicStepComponent
  tool_name: "build_review_merge_request_context"
  inputs:
    - from: "context:goal"
      as: "mr_iid"
    - from: "context:project_id"
      as: "project_id"
  ui_log_events:
    - "on_tool_execution_success"
    - "on_tool_execution_failed"
```

**Outputs:**
- `context:{name}.tool_responses`
- `context:{name}.execution_result`
- `context:{name}.error`

---

## Prompts (locally-defined)

```yaml
prompts:
  - name: "my_prompt"            # Human label
    prompt_id: "my_prompt"       # Must match component's prompt_id
    unit_primitives: []          # Always empty list for custom flows
    prompt_template:
      system: |
        [System instructions]
      user: |
        [User message with {{variable}} placeholders]
    params:
      timeout: 300               # Seconds. Default: 180.
```

**Template variables:** Any `as:` alias from the component's `inputs` block becomes a `{{variable}}`.

**`placeholder: history`** is auto-injected by the runtime. You don't need to include it.

**Deprecated:** `model:` field — silently ignored.

---

## Routers

### Simple router
```yaml
routers:
  - from: "step1"
    to: "step2"
  - from: "step2"
    to: "end"
```

### Conditional router
```yaml
routers:
  - from: "classifier"
    condition:
      input: "context:classifier.final_answer"
      routes:
        "approve": "executor"
        "reject": "abort"
        default_route: "executor"     # Fallback if no route matches
```

### Built-in terminals
- `to: "end"` — sets workflow status `COMPLETED`
- `to: "abort"` — sets workflow status `ERROR`

---

## Inputs — context key formats

| Key | Content |
|---|---|
| `context:goal` | Trigger content (format depends on trigger type — see `docs/04-triggers.md`) |
| `context:project_id` | Numeric project ID as a string, e.g. `"77029787"`. All built-in tools accept both numeric IDs and URL-encoded paths. See gotcha #20 in `docs/08-gotchas.md`. |
| `context:{component}.final_answer` | AgentComponent output |
| `context:{component}.tool_responses` | OneOff/Deterministic tool result |
| `context:{component}.execution_result` | `"success"` or `"failed"` |
| `literal: true` | Use the `from:` value as a literal string, not a state lookup |

---

## Tool options

Override any tool parameter so the LLM cannot change it:

```yaml
toolset:
  - "get_issue"                              # simple — LLM controls all params
  - "create_merge_request_note":             # object — options override LLM
      internal: true
  - "list_merge_request_diffs":
      per_page: 100
```

Option keys are validated against the tool's input schema at initialization. Invalid keys raise a `ValueError` at flow start.

---
_Last verified: GitLab 19.0 / 2026-05-21. Tool names change between minor versions — re-verify against [`built_in_tool_definitions.rb`](https://gitlab.com/gitlab-org/gitlab/-/blob/master/ee/lib/ai/catalog/built_in_tool_definitions.rb) before relying on `docs/02-tools-catalog.md`._