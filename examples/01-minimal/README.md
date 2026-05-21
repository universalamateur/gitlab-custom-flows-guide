# Example 01: Minimal Flow — Issue Labeler

The simplest possible working flow. Use this as a reference for the bare minimum structure.

## What it does

Triggered when a label-bot user is assigned to an issue. Reads the issue, then posts a comment with label suggestions.

## Why this is the minimal example

- 1 read tool + 1 write tool
- 2-phase pattern (gather → output)
- No repo file reading
- Shortest valid timeout (180s)

## Architecture

```
trigger (assign) → AgentComponent
  Phase 1: get_issue
  Phase 2: create_issue_note
→ end
```

## Trigger

Assign the service account user to an issue.

## Test with Duo CLI

```bash
export GL_PAT=glpat-...

duo run \
  --flow-config examples/01-minimal/flow.yml \
  --flow-config-schema-version v1 \
  --gitlab-host https://gitlab.com \
  --project your-group/your-project \
  -g "42"
```

Replace `42` with an actual issue IID in your project.
