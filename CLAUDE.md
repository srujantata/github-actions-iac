# github-actions-iac — LLM Context

## What This Repo Does
Reusable GitHub Actions workflows for IaC automation. All AWS authentication uses OIDC — no long-lived access keys anywhere.

## Workflows
| File | Trigger | What It Does |
|------|---------|-------------|
| `workflows/terraform-plan.yml` | PR to main | Init + validate + plan, posts diff as PR comment |
| `workflows/terraform-apply.yml` | Push to main | Apply with environment gate (manual approval for prod) |
| `workflows/drift-detection.yml` | Cron: daily 06:00 UTC | Runs `terraform plan` and alerts on drift |
| `workflows/cost-estimate.yml` | PR to main | Infracost estimate comment on PR |

## OIDC Auth Pattern (copy this exactly)
```yaml
permissions:
  id-token: write   # REQUIRED for OIDC
  contents: read

steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::${{ secrets.AWS_ACCOUNT_ID }}:role/GitHubActionsRole
      aws-region: us-east-1
```
The IAM role `GitHubActionsRole` is created by `aws-eks-platform/terraform/global/main.tf`.
Trust policy scoped to `repo:srujantata/*:*` — any repo in the org can assume it.

## Required Secrets (set in each repo's Settings → Secrets)
| Secret | Where to get it |
|--------|----------------|
| `AWS_ACCOUNT_ID` | AWS Console → top-right account menu |
| `TF_STATE_BUCKET` | Output of `terraform/global` apply |

## Key Conventions
- **Terraform version**: pinned to `1.8.5` in all workflows — never use `latest`
- **Matrix strategy**: plan runs across `[dev, staging, prod]` in parallel
- **Environment gates**: `environment: production` block requires manual approval before apply
- **PR comments**: plan output truncated to last 60,000 chars to avoid GitHub limits
- **Fail-fast: false**: one environment failing doesn't cancel others

## Anti-Patterns to Avoid
- `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` as secrets — OIDC replaces these entirely
- `terraform apply -auto-approve` on prod without environment gate
- Storing `.tfstate` files in the repo
- Using `actions/checkout@v2` or older — always `@v4`
- `--no-verify` on commits to bypass pre-commit hooks

## Related Repos
- `aws-eks-platform` — consumes these workflow patterns directly
- `infra-prompt-engine` — its PRs trigger the plan workflow in aws-eks-platform
