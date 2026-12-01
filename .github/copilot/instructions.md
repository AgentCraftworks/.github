# GitHub Copilot Instructions — AgentCraftworks Organization

> These instructions apply to ALL repositories in the AgentCraftworks organization.
> Individual repos may provide additional repo-specific instructions.

## Security-First Authentication

When working with GitHub Actions workflows (`.github/workflows/`):

### NEVER use Personal Access Tokens (PATs)
- Replace any `secrets.*_PAT` with GitHub App Tokens
- Use `actions/create-github-app-token@v1` with `GH_APP_ID` and `GH_APP_PRIVATE_KEY`
- This applies to ALL workflows — no exceptions

### Reusable workflow secret naming
- Reusable workflow interfaces (`workflow_call`) must use generic secret names: `GH_APP_ID` and `GH_APP_PRIVATE_KEY`.
- Inside reusable workflows, reference only `secrets.GH_APP_ID` / `secrets.GH_APP_PRIVATE_KEY`.
- Caller workflows may keep app-specific secret storage names (for example `AGENTCRAFTWORKS_APP_ID` / `AGENTCRAFTWORKS_APP_PRIVATE_KEY`) but must map those to reusable workflow-call secrets named `GH_APP_ID` / `GH_APP_PRIVATE_KEY`.
- Avoid mixed secret-name pairs inside the same workflow boundary.

### NEVER store Azure credentials as secrets
- Always use OIDC federated credentials for Azure authentication
- Use `azure/login@v2` with `client-id`, `tenant-id`, `subscription-id`
- Include `permissions: id-token: write` in any job that authenticates to Azure

### Token selection by agent tier
- **T1-T2 agents** (read/comment only): Use `secrets.GITHUB_TOKEN` with scoped `permissions:` block
- **T3+ agents** (write operations): Use GitHub App Token via `actions/create-github-app-token@v1`

### Every workflow MUST have
- A `permissions:` block with least-privilege scopes
- An engagement level comment in the header (e.g., `# Engagement Level: T2 (Advisor)`)
- `actions/checkout@v6` (not older versions)
- `environment:` on deploy jobs for protection rules

## Coding Agent Orchestration (4-Tier)

- **Local**: `@code-reviewer` (fast iteration)
- **Dev**: `@code-reviewer`, `@test-specialist`, `@documentation-expert` + specialists
- **Staging**: Core + `@security-specialist` (blocking), `@compliance-auditor` (blocking)
- **Production**: All agents (blocking); requires approvals from `@release-manager`, `@security-auditor`

## Environment Strategy
- Feature branches → CI only (build + test)
- `staging` branch → Deploy to staging Azure environment
- `main` branch → Deploy to production Azure environment
- Infrastructure provisioning → `deploy-azd.yml` (manual trigger with environment selection)

## GitHub API Rate Limits
- Check before heavy operations (>50 calls): `gh api rate_limit`
- Use `git/trees/{sha}?recursive=1` for bulk file reads (1 request vs N)
- If you hit 403: Stop immediately, report reset time, pause

## Coding Conventions
- **Env vars**: Use `GH_*` for custom names; retain `GITHUB_TOKEN` where the consuming tool expects it.
- **GitHub API**: Use `octokit.request()`, NOT `.rest.*` methods
- **Types**: Use `unknown` over `any`, strict null checks
- **Logging**: Structured `{ msg, key: value }` pattern
- **Error handling**: Graceful try/catch with structured logging

## Best Practices
- Use **git worktrees** for parallel development (3-5x productivity)
- Switch to **plan mode** when encountering unexpected failures
- Delegate to **subagents** for specialized tasks (security, testing, docs)
- Update **agent instruction files** after every correction (self-learning)

## Always Ask First

Before making significant changes:
- "Should I create a Git branch for this work?"
- "Should I use a git worktree for parallel development?"
- "Do we need security-specialist review for this change?"
- "Which environment (dev/staging/prod) does this target?"
- "Should I update agent instruction files with this lesson?"

---

**Maintained By**: AgentCraftworks Organization
**Standard Version**: 2.0


## Document Routing & SharePoint Taxonomy

When generating, saving, or referencing documents across AICraftworks and AgentCraftworks:

### 1. AICraftworks Consulting Proposals & Client Deliverables
* **Scope**: Client proposals, SOWs, bids, pitch estimates, RFP responses, client strategy decks.
* **SharePoint Destination**: [AI Craftworks Site - Consulting/Proposals](https://agentcraftworks.sharepoint.com/Shared%20Documents/Forms/AllItems.aspx?id=%2FShared%20Documents%2FConsulting%2FProposals&viewid=026cf57a%2D52b6%2D4242%2Db292%2D4d2eda001ac7)
* **Local Sync Folder**: C:\Users\jenp\OneDrive\AI Craft Works\Proposals\ and C:\Users\jenp\OneDrive\AI Craft Works\Consulting\Proposals\

### 2. AgentCraftworks Product Documents
* **Scope**: Architecture specs, PRDs, engineering roadmaps, north-star documents, design documents, and product team deliverables.
* **SharePoint Destination**: [AgentCraftworksProductTeam](https://agentcraftworks.sharepoint.com/sites/AgentCraftworksProductTeam)
* **Local Sync Folder**: C:\Users\jenp\OneDrive - AI Craft Works, LLC\AgentCraftworks\
