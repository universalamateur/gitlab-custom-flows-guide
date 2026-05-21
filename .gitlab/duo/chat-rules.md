# Chat rules — gitlab-custom-flows-guide

Project-specific response rules for GitLab Duo Chat, agents, and flows
(excluding the Code Review Flow — see `mr-review-instructions.yaml` for that).

Docs: https://docs.gitlab.com/user/duo_agent_platform/customize/custom_rules/

## Always

- Read `AGENTS.md` before answering any question about flow design, schema,
  or tool selection. It contains the authoritative project conventions.
- When proposing a new flow, start from `templates/phase-aware-single-agent.yml`
  unless the user explicitly asks for a single-shot or deterministic flow.
- Cite the exact file path under `docs/` or `examples/` you are basing
  guidance on, so the user can verify.

## Never

- Never generate a `model:` field inside a prompt block — it is silently
  ignored by the runtime and confuses readers.
- Never propose `environment: chat` or `environment: chat-partial` for a
  custom flow. Only `environment: ambient` is supported.
- Never chain multiple `AgentComponent`s as a substitute for phase-aware
  prompting. A single phase-aware agent is more reliable.
- Never instruct an agent to "first do X, then do Y" without explicit phase
  detection — the static user prompt is re-injected after every tool call.
- Never invent tool names. Tools must exactly match
  `built_in_tool_definitions.rb`; typos fail silently at runtime.
  See `docs/02-tools-catalog.md`.
- Never claim MCP credential injection works for all patterns — it is
  currently broken for most. See `docs/06-mcp-integration.md`.

## Style

- Prefer short, copy-pasteable YAML snippets over prose explanations.
- When asked "which tool does X?", answer with the exact tool name first,
  then a one-line justification.
- When debugging, ask the user to run `duo run --flow-config <path>` locally
  before assuming the upload to AI Catalog is the problem.
