# Example 04: Conditional Routing — Bug Triage

Shows how to implement branching logic within a single AgentComponent. The agent
reads an issue, classifies it, and then calls a different tool depending on the type.

## What it does

Reads an issue and routes to one of three actions:
- **Bug** → `update_issue` with a reproduction steps template appended
- **Feature request** → `create_issue_note` with structured clarifying questions
- **Unclear** → `create_issue_note` asking for type clarification

## Architecture

```
trigger (assign) → AgentComponent
  Phase 1: get_issue
  Phase 2: [classify] → update_issue OR create_issue_note
→ end
```

## Key pattern: LLM-driven conditional routing

True router components in the flow schema require deterministic condition expressions.
For LLM-based decisions (classify, route, decide), keep everything in a single
AgentComponent and let the prompt describe the branching logic.

```yaml
PHASE 2 CLASSIFICATION LOGIC
  BUG → call update_issue(...)
  FEATURE REQUEST → call create_issue_note(...)
  UNCLEAR → call create_issue_note(...)
```

The agent picks which tool to call based on its classification.

## When to use real routers vs. LLM routing

| Scenario | Approach |
|---|---|
| Branch based on LLM decision | Single AgentComponent with conditional Phase 2 prompt |
| Branch based on tool output value | Router component with `condition:` expression |
| Two completely different workflows | Two AgentComponents with a Router between them |

## Extending this pattern

To add a "security issue" branch that creates a confidential issue:

```yaml
SECURITY ISSUE — CVE, credentials, injection, SSRF
→ call create_issue(title="[SECURITY] " + original title, confidential=true, description=...)
```

Add `create_issue` to the toolset and extend the classification block.
