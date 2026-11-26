# GitLab Custom Flows Guide

![Project logo](./logo.png)

[Lead repository on GitLab](https://gitlab.com/universalamateur1/gitlab-custom-flows-guide)

Developer guide and AI skill library for building [GitLab Duo Agent Platform custom flows](https://docs.gitlab.com/user/duo_agent_platform/flows/custom/).

## What this repo is

Custom flows let you define your own agentic workflows on top of GitLab Duo Agent Platform — the same infrastructure that powers Duo's built-in Code Review, Fix Pipeline, and SAST FP Detection flows.

This repository gives developers and AI assistants everything needed to go from idea to working flow:

| Directory | Purpose |
|---|---|
| `docs/` | Reference docs on schema, tools, prompting, triggers, gotchas |
| `skills/` | AI assistant slash-commands (Claude Code, Duo CLI, Codex) |
| `examples/` | Verified working flows, annotated |
| `templates/` | Copy-paste YAML starting points |

## Quick start

1. Copy `templates/phase-aware-single-agent.yml` into `.gitlab/duo/flows/my-flow.yml` in your project
2. Read `docs/00-quick-start.md` for the 10-minute path to a working flow
3. For AI-assisted development, paste `skills/SKILL-build-custom-flow.md` into your session

## AI assistants

Read `AGENTS.md` first — it contains the rules, patterns, and context an AI assistant needs to help build or debug custom flows correctly.

## Status

Custom flows are **Beta** in GitLab 19.0 (GA target 19.1). The schema, trigger types, and tool names may change between minor versions. Track changes in `docs/08-gotchas.md`.

## Key resources

- [Flow Registry v1 spec](https://gitlab.com/gitlab-org/modelops/applied-ml/code-suggestions/ai-assist/-/blob/main/docs/flow_registry/v1.md) — canonical internal reference
- [Public custom flows docs](https://docs.gitlab.com/user/duo_agent_platform/flows/custom/)
- [Custom flows schema](https://docs.gitlab.com/user/duo_agent_platform/flows/custom_flows_schema/)
- [Available tools source](https://gitlab.com/gitlab-org/gitlab/-/blob/master/ee/lib/ai/catalog/built_in_tool_definitions.rb)
