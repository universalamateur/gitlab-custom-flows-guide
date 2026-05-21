# AGENTS.md — Custom Flows Guide

This file is the primary context source for AI assistants (Claude Code, Duo CLI, Codex) working in this repository. Read it before helping a developer build, debug, or extend a GitLab Duo Agent Platform custom flow.

## What you are helping with

GitLab Duo Agent Platform (DAP) custom flows are YAML-defined agentic workflows that run inside a GitLab project. They use the same flow registry as built-in flows (Code Review, Fix Pipeline, SAST FP Detection). The developer describes what they want; you help produce a working YAML, debug failures, and pick the right tools and prompting patterns.

## The single most important thing to know

**DAP re-injects the static user prompt after every tool call.** This means a naive sequential prompt ("first call A, then call B, then call C") will always fail — the agent sees the same prompt again after step A and doesn't know it already ran. Every multi-step flow must use **phase-aware prompting**: the agent detects its phase by checking whether JSON tool results are visible above its instructions in the conversation history.

See `docs/03-phase-aware-prompting.md` and `templates/phase-aware-single-agent.yml` for the proven pattern.

## Rules for building flows

### Schema rules (enforced by the runtime)

- `version: "v1"` — always
- `environment: ambient` — only value allowed for AI Catalog / custom flows
- Component names must not contain `:` or `.`
- `prompt_version` omitted or `null` → uses locally-defined prompt from the `prompts:` block
- `placeholder: history` in prompts is **auto-added** by the runtime; including it explicitly is harmless but redundant
- `model` field in prompts is **not supported** — model is determined by group/instance settings
- `response_schema_id` / `response_schema_version` in AgentComponent are **not supported** in custom flows
- `environment: chat` and `environment: chat-partial` are **not supported** in custom flows
- `HumanInputComponent` is defined in the spec but **not yet available** in the AI Catalog

### Inputs pattern

Always declare both `context:goal` and `context:project_id` as explicit inputs:

```yaml
inputs:
  - from: "context:goal"
    as: "issue_iid"        # or mr_iid, pipeline_id, etc.
  - from: "context:project_id"
    as: "project_id"
```

Omitting `context:project_id` is the #1 cause of agent confusion — the agent won't know which project it's working in.

### Prompting rules

- Lead every system prompt with phase detection logic before any other instructions
- Add IRON RULES / ABSOLUTE RULES that explicitly forbid text output without tool calls
- In Phase 1: list exactly which tools to call, call them in parallel
- In Phase 2: list exactly which tool(s) to call AND which Phase 1 tools NOT to call again
- Include explicit template variables (`{{project_id}}`, `{{issue_iid}}`) in the user message so the agent sees them even if the inputs block fails

### Toolset rules

- Only list tools you actually need — extra tools increase ambiguity
- Tool names must exactly match `built_in_tool_definitions.rb` — typos fail silently at runtime
- See `docs/02-tools-catalog.md` for the full verified list

### Testing

- Upload to AI Catalog by pasting from `version: "v1"` onwards (not the comment header)
- Enable on the project or group, then trigger via assign/mention in the UI
- View results in the job log: **Project → CI/CD → Pipelines → [triggered pipeline] → View job**
- Debug using `[RunController] Tool completed: N` counts in the job log (see `skills/SKILL-debug-flow.md`)

## Component type decision tree

```
Does the task require multi-turn reasoning or seeing tool results to decide next steps?
  YES → AgentComponent (with phase-aware prompting)
  NO  → Does it need one round of tool generation with retry on error?
          YES → OneOffComponent
          NO  → Is it a single deterministic tool call with known args?
                  YES → DeterministicStepComponent
```

## Available skills

| Skill file | When to invoke it |
|---|---|
| `skills/SKILL-build-custom-flow.md` | User wants to build a new flow from scratch |
| `skills/SKILL-debug-flow.md` | Flow is failing or stuck |
| `skills/SKILL-pick-tools.md` | User needs to know which tool does X |
| `skills/SKILL-write-phase-aware-prompt.md` | Writing or fixing a multi-step agent prompt |

## Key files

| File | Contents |
|---|---|
| `docs/01-schema-reference.md` | Every YAML field with defaults and constraints |
| `docs/02-tools-catalog.md` | All 80+ tools grouped by category |
| `docs/03-phase-aware-prompting.md` | The phase-detection pattern with worked examples |
| `docs/04-triggers.md` | All trigger types and exact `context:goal` formats |
| `docs/08-gotchas.md` | 24 undocumented production failures and fixes |
| `examples/02-issue-enhancer/flow.yml` | Proven working flow — copy as starting point |
| `examples/05-impl-planner/flow.yml` | Production-tested implementation planner with error correction |
| `templates/phase-aware-single-agent.yml` | Blank template with phase detection wired |
| `templates/minimal-flow.yml` | Simplest valid flow |

## What NOT to do

- Do not generate a `model:` field inside prompts — it is silently ignored and confusing
- Do not use `environment: chat` for custom flows — only `ambient` is supported
- Do not chain multiple AgentComponents to replace phase-aware prompting — a single phase-aware agent is more reliable
- Do not tell the agent to "first do X, then do Y" without explicit phase detection — it will repeat X on every turn
- Do not promise MCP credential injection works in the current flow runner — it is broken for most patterns (see `docs/06-mcp-integration.md`)
- Do not skip the AI Catalog upload → enable → trigger cycle before declaring a flow ready

## Repository layout

```
.
├── AGENTS.md                              ← you are here (authoritative context)
├── README.md                              ← human-facing entry point
├── CODEOWNERS                             ← protects the prompt-injection surface
├── .gitlab/duo/
│   ├── agent-config.yml                   ← DAP executor: image + setup_script + cache
│   ├── chat-rules.md                      ← Chat / agent / flow rules (not Code Review)
│   └── mr-review-instructions.yaml        ← Code Review Flow rules, scoped by file pattern
├── docs/                                  ← reference: schema, tools, prompting, triggers, gotchas
├── examples/                              ← verified working flows
├── templates/                             ← copy-paste YAML starting points
└── skills/                                ← AI-assistant slash-commands
```

## Security: indirect-prompt-injection surface

AGENTS.md, everything under `.gitlab/duo/`, and everything under `skills/` is read
verbatim by AI agents as authoritative context. A change to any of these files can
silently redirect every Chat session, Duo flow, and Code Review run in this project.
Treat changes with the same review rigor as a CI pipeline change — `CODEOWNERS`
enforces a required human approver on all of them.
