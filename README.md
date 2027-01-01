# NEXQORA PMO System

This repository is where the NEXQORA product is built, from idea to production, in **9 phases**. Each phase needs the
owner's approval before the next one starts. What the product does is defined in phase 01 (Idea), in `docs/01-idea/`.

**How approval works:** each phase is one pull request. Merging it is the approval. The Gate check blocks a pull request
that skips a phase.

## Day to day

| You want to… | Do this in Claude Code |
|---|---|
| See where the project is | `/phase status` |
| Start the next phase | `/phase next` |
| Request changes | Comment on the phase pull request; the same pull request is updated |
| Approve a phase | Merge the phase pull request |
| Change something already approved | Ask for a change request, then merge its `cr/NNN-*` pull request |

## What's inside

| Path | What it is |
|---|---|
| `CLAUDE.md` | The rules every agent follows |
| `.claude/agents/` | One agent per phase, plus accessibility and web performance auditors |
| `.claude/skills/` | `/phase` runner and `ui-ux-pro-max` design ideas |
| `.claude/references/` | UI quality rules, optional tools, third-party sources and licences |
| `templates/` | Templates for every deliverable. Copy them, never edit them here |
| `docs/` | Deliverables of each phase and the traceability matrix |
| `gates/` | Approval files, one per approved phase |
| `.github/` | Pull request checklists and workflows: CI, Security, Gate check, Deploy |
| `scripts/` | `gate-check.sh`, and `bootstrap-product.sh` from the template |

The rules, agents, skills, templates and workflows are copied from the owner's template repository, `Moaaz1996/Agents`, at commit
`9478912` (2027-01-01), plus one Gate check fix (renamed gate files count as deleted). Shared improvements are made there first, then copied here.

## Deployment settings (phase 09)

Nothing deploys until the variable `DEPLOY_TARGET` is set. In GitHub → Settings → Secrets and variables → Actions:

- Variable `DEPLOY_TARGET`: `vercel` or `azure`, as decided in phase 04.
- **Vercel** secrets: `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`.
- **Azure** secrets: `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`. Variables: `AZURE_WEBAPP_NAME_STAGING`,
  `AZURE_WEBAPP_NAME_PRODUCTION`. Federated credential subject: `repo:<owner>/<repo>:ref:refs/heads/main`.
- Optional variables: `SMOKE_URL_STAGING`, `SMOKE_URL_PRODUCTION`.

Never paste secrets into chat or commit them.

**Releasing to production:** merge the phase 09 pull request, create a tag such as `v1.0.0` on `main`, then run
**Actions → Deploy → Run workflow** with `production` and the version typed twice. Only the owner can do this.
