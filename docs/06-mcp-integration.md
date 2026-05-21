# MCP Integration

The honest field guide. What works, what's broken, and what's coming.

## Status summary (as of GitLab 19.0 / 2026-05)

| Scenario | Status |
|---|---|
| Read-only MCP tools (no auth needed) | Works |
| MCP tools with static credentials baked into image | Works (hacky) |
| MCP tools using `${CI_VARIABLE}` interpolation in `mcp.json` | **Broken** |
| MCP tools using OAuth / SSE-based auth (e.g. Atlassian, Jira) | **Broken** |
| MCP + Custom flows in AI Catalog | **Broken for most real-world patterns** |
| External MCPs in flows — full production support | FY27Q2 at earliest |

---

## Why credential injection is broken

Three independent layers all strip environment variables before the MCP server process:

1. **L1 — Workload gate:** The executor's workload sandbox does not pass arbitrary CI/CD variables to subprocess environments
2. **L2 — SRT env strip:** The Sandbox Runtime (`-i` flag) strips all env vars not on a safe-list
3. **L3 — MCP SDK safe-list:** The MCP SDK has its own env var allowlist

`${CI_VARIABLE}` interpolation in `.gitlab/duo/mcp.json` works in CI but does NOT work in the flow runner context — the string is passed literally, not expanded.

---

## What the Atlassian/Jira demo shows vs. reality

The `jira-to-mr-custom-flow` demo that circulates in GitLab workshops shows:

```json
{
  "mcpServers": {
    "atlassian": {
      "url": "https://mcp.atlassian.com/v1/sse",
      "env": { "ATLASSIAN_TOKEN": "${ATLASSIAN_TOKEN}" }
    }
  }
}
```

This **does not work** in a real flow runner:
- The `${ATLASSIAN_TOKEN}` is not expanded
- The Atlassian SSE MCP uses OAuth, which requires a browser redirect — impossible in a headless runner
- Do not demo this to customers until the credential-injection chain is documented and fixed

---

## What does work today

### Pattern 1: Read-only, no-auth MCP servers

MCP servers that don't require authentication (public endpoints, local network tools) work fine.

```json
{
  "mcpServers": {
    "public-tool": {
      "command": "npx",
      "args": ["-y", "some-public-mcp-server"]
    }
  }
}
```

### Pattern 2: Credentials baked into custom Docker image

If you use a custom `agent-config.yml` image:

```yaml
# agent-config.yml
image: registry.example.com/my-flow-image:v1.0
setup_script: |
  echo '{"mcpServers":{"jira":{"command":"jira-mcp","args":["--token","LITERAL_TOKEN_VALUE"]}}}' \
    > /workspace/.gitlab/duo/mcp.json
```

The token is baked into the image — not a CI variable, not interpolated. This is only acceptable for non-sensitive tools or internal network tools.

---

## MCP tools in the toolset

MCP tools are **NOT listed** in the `toolset:` block. They are discovered and loaded dynamically at runtime from `.gitlab/duo/mcp.json`. The agent sees them alongside the built-in tools.

```yaml
toolset:
  - "get_issue"
  # Do NOT add MCP tool names here — they auto-load from mcp.json
```

---

## What's coming

Per Amanda Rueda (GitLab PM, 2026-04-29): External MCPs in Custom Flows is planned for FY27Q2 (19.2–19.3 timeframe). No committed date.

The planned solution will expose a credential injection mechanism that works with the flow runner context.

---

## Alternative today: `gitlab_api_get` + `gitlab_graphql`

For many use cases where you'd reach for an MCP, the built-in `gitlab_api_get` (read-only REST) and `gitlab_graphql` (read-only GraphQL) cover the gap:

```yaml
toolset:
  - "gitlab_api_get"     # Any GET endpoint: /api/v4/projects/:id/...
  - "gitlab_graphql"     # Any read-only GraphQL query
```

These work without any MCP setup.

---
_Last verified: GitLab 19.0 / 2026-05-21. Tool names change between minor versions — re-verify against [`built_in_tool_definitions.rb`](https://gitlab.com/gitlab-org/gitlab/-/blob/master/ee/lib/ai/catalog/built_in_tool_definitions.rb) before relying on `docs/02-tools-catalog.md`._