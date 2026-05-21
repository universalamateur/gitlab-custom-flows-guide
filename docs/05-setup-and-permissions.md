# Setup and Permissions

## Role requirements

| Action | Required role |
|---|---|
| View flows in AI Catalog | Any authenticated user |
| Enable a flow for a group | Owner of the top-level group |
| Enable a flow for a project | Maintainer or Owner |
| Create/upload a flow to AI Catalog | Any authenticated user |
| Delete a flow from AI Catalog | Administrator only |
| Trigger a flow (via assign/mention) | Developer+ on the project |

## Service account setup

Every custom flow needs a service account — the identity the flow acts as.

### Option A: Project Access Token (simplest for testing)

1. **Settings → Access Tokens → New project access token**
2. Scopes: `api`
3. Role: `Maintainer`
4. Save the token value

**Note:** This is a bot user (`user.bot == true`) — it CANNOT trigger workflows via REST API. Use it only for human triggers (assign/mention via UI).

### Option B: Personal Access Token (required for REST API triggers)

1. Create or use a real human user account
2. **Profile → Access Tokens → New personal access token**
3. Scopes: `api`
4. The user needs Developer+ on the project

This works for both UI triggers and REST API triggers.

### Option C: Group-managed service account + Duo seat (production)

For production pilot use with real users:

1. **Group → Settings → Service Accounts → Create service account**
2. Assign a Duo Pro or Duo Enterprise seat to the account
3. Add the account as Developer on projects where flows should run
4. Naming convention: `ai-<flow-name>-<group>`

---

## Enabling a flow

1. Upload the flow YAML to **gitlab.com/explore/ai-catalog/flows** → New flow
2. Set visibility (Private recommended during development)
3. In your group: **Settings → Duo features → Custom flows → Enable**
4. Select the flow and enable for the group

---

## Agent-config.yml (optional)

If your flow needs a custom Docker image or network policy, add `.gitlab/duo/agent-config.yml` to the project's default branch:

```yaml
image: registry.gitlab.com/your/image:v1
setup_script: |
  pip install my-dependency
network_policy:
  include_recommended_allowed: true
  allowed_domains:
    - "api.example.com"
  denied_domains:
    - "*.internal.corp"
```

**Important:** This file is also only read from the default branch.

---

## Runner requirements

The project's group must have access to a runner tagged `gitlab--duo` (double dash). On GitLab.com, this is handled automatically. On Dedicated/Self-Managed, verify the tag with the infrastructure team.

---

## Hardened image (for security-sensitive flows)

GitLab provides a hardened UBI 9 image for flows that need network isolation:

```
registry.gitlab.com/gitlab-org/duo-workflow/default-docker-image/workflow-generic-image-hardened
```

If using a custom image with SRT (Sandbox Runtime), you must include:

```dockerfile
RUN npm install -g @anthropic-ai/sandbox-runtime@0.0.20
```

---
_Last verified: GitLab 19.0 / 2026-05-21. Tool names change between minor versions — re-verify against [`built_in_tool_definitions.rb`](https://gitlab.com/gitlab-org/gitlab/-/blob/master/ee/lib/ai/catalog/built_in_tool_definitions.rb) before relying on `docs/02-tools-catalog.md`._