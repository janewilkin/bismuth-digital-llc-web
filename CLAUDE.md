# Project Context

## Overview

Landing page for Bismuth Digital LLC — a static HTML site hosted on S3 with CloudFront distribution.

## Architecture

```
index.html                 # Landing page (single-page static site)

docs/
└── aws-manifest.md        # AWS infrastructure manifest for bismuth-aws-org

workflow/
└── next-steps.md          # Remaining provisioning tasks

.github/
└── workflows/             # CI/CD (S3 sync + CloudFront invalidation)

.claude/
├── settings.json          # Permissions and hooks
├── ship.json              # Ship workflow settings
├── template.json          # Template repo reference
├── hooks/                 # Auto-linting, venv activation
└── skills/                # 19 skill definitions
```

## Claude Skills

This project includes Claude Code skills for development:

| Skill | Purpose |
|-------|---------|
| `/lint` | Run linters and formatters |
| `/test` | Run tests with coverage |
| `/review` | Code review for issues |
| `/bash-review` | Review bash scripts for issues |
| `/docs` | Review documentation and comments |
| `/check` | Full validation pipeline |
| `/init-from-template` | Create new project from template (local only) |
| `/init-project` | Create new project with GitHub repository |
| `/sync-config` | Compare config against template |
| `/comic` | Generate SVG explainer comics about the project |
| `/ship` | Commit, PR, merge, and sync local repo |
| `/version` | Bump version, create and push git tag |
| `/claim-tasks` | Claim tasks from NEXT-STEPS.md for parallel worktree agents |
| `/release-tasks` | Release claimed tasks back to the work queue |
| `/cost-estimate` | Estimate API costs and suggest optimizations |
| `/model-alternatives` | Find free open-source replacements for paid API calls |
| `/prompt-review` | Review AI prompts for quality and suggest improvements |
| `/next-steps` | Identify, consolidate, and maintain project next steps |
| `/aws-manifest` | Generate AWS infrastructure manifest for bismuth-aws-org |
