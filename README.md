# github-actions-iac

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=github-actions&logoColor=white)
![OIDC](https://img.shields.io/badge/Auth-OIDC-4CAF50)
![Terraform](https://img.shields.io/badge/Terraform-1.8-7B42BC?logo=terraform)
![AWS](https://img.shields.io/badge/AWS-IAM%20OIDC-FF9900?logo=amazon-aws)
![License](https://img.shields.io/badge/license-MIT-blue)

> Reusable GitHub Actions workflows for Terraform IaC automation.
> **Zero long-lived AWS credentials** — all authentication via OpenID Connect (OIDC).
> No `AWS_ACCESS_KEY_ID` or `AWS_SECRET_ACCESS_KEY` stored anywhere in GitHub.

---

## Why OIDC (No Static Keys)

Traditional approach stores `AWS_ACCESS_KEY_ID` as a GitHub Secret — a long-lived credential that never expires and can be leaked through log output, third-party Actions, or repo forks.

OIDC eliminates this entirely:

```
GitHub Actions job starts
        ↓
GitHub mints a short-lived OIDC token (JWT, valid for job duration only)
        ↓
AWS STS verifies the token against the registered OIDC provider
        ↓
AWS issues temporary credentials (valid 1 hour, auto-expire)
        ↓
Terraform runs with those credentials — no static keys anywhere
```

The trust relationship is scoped to a specific repo:
```
repo:srujantata/*:*   ← only jobs from this GitHub org/repo can assume the role
```

---

## Workflows

### `terraform-plan.yml` — PR Validation

**Trigger:** Any pull request that modifies `terraform/**`

**What it does:**
1. Checks out the PR branch
2. Assumes `GitHubActionsRole` via OIDC (no stored keys)
3. Runs `terraform init` (reads state from S3)
4. Runs `terraform validate`
5. Runs `terraform plan -out=tfplan`
6. Posts the plan diff as a PR comment — reviewers see exactly what will change before merging

```yaml
# Usage in your PR:
# 1. Open PR touching any terraform/** file
# 2. Workflow fires automatically
# 3. Check the "terraform-plan" status check
# 4. Expand the PR comment to see the plan output
```

**Example PR comment:**
```
## Terraform Plan — poc environment

+ module.vpc.aws_vpc.this   will be created
+ module.eks.aws_eks_cluster.this   will be created

Plan: 47 to add, 0 to change, 0 to destroy.
```

---

### `terraform-apply.yml` — Production Apply

**Trigger:** Push to `main` branch (after PR merge)

**What it does:**
1. Assumes `GitHubActionsRole` via OIDC
2. Runs `terraform init`
3. Requires manual approval gate (GitHub Environment protection rule)
4. Runs `terraform apply -auto-approve` on approval
5. Posts apply output as workflow summary

**Environment gate setup:**
```
GitHub → Settings → Environments → "production"
  → Required reviewers: srujantata
  → Deployment branches: main only
```

---

### `drift-detection.yml` — Daily Drift Check

**Trigger:** Cron `0 9 * * *` (9 AM UTC daily) + manual `workflow_dispatch`

**What it does:**
1. Assumes `GitHubActionsRole` via OIDC
2. Runs `terraform plan` against live AWS state
3. If no drift → posts ✅ green badge to commit status
4. If drift detected → opens a GitHub Issue with the diff and assigns it

**Example drift issue body:**
```
## Terraform Drift Detected — 2026-05-18

The following resources differ from state:

~ aws_eks_node_group.poc_nodes
    desired_size: 2 → 3   (manual scaling outside Terraform)

Run `terraform apply` to reconcile, or update the state if change was intentional.
```

---

## OIDC Setup — How It Was Configured

The OIDC provider and IAM role are provisioned in `aws-eks-platform/terraform/global/main.tf`:

```hcl
# GitHub OIDC identity provider
resource "aws_iam_openid_connect_provider" "github" {
  url             = "https://token.actions.githubusercontent.com"
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = ["6938fd4d98bab03faadb97b34396831e3780aea1"]
}

# IAM role trusted by GitHub Actions
resource "aws_iam_role" "github_actions" {
  name = "GitHubActionsRole"

  assume_role_policy = jsonencode({
    Statement = [{
      Effect    = "Allow"
      Principal = { Federated = aws_iam_openid_connect_provider.github.arn }
      Action    = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringLike = {
          "token.actions.githubusercontent.com:sub" = "repo:srujantata/*:*"
        }
      }
    }]
  })
}
```

---

## Using These Workflows in Your Repo

### 1 — Reference as reusable workflow

```yaml
# .github/workflows/my-deploy.yml
jobs:
  plan:
    uses: srujantata/github-actions-iac/.github/workflows/terraform-plan.yml@main
    with:
      environment: poc
      working_directory: terraform/environments/poc
    secrets:
      AWS_ROLE_ARN: ${{ secrets.AWS_ROLE_ARN }}
```

### 2 — Required GitHub Secrets (repo or org level)

| Secret | Value | Notes |
|--------|-------|-------|
| `AWS_ROLE_ARN` | `arn:aws:iam::296214942633:role/GitHubActionsRole` | From bootstrap output |
| `AWS_REGION` | `us-east-1` | |
| `TF_STATE_BUCKET` | `devops-tfstate-296214942633` | From bootstrap output |

No `AWS_ACCESS_KEY_ID` or `AWS_SECRET_ACCESS_KEY` needed — ever.

### 3 — Required permissions in your workflow

```yaml
permissions:
  id-token: write   # Required: lets GitHub mint OIDC token
  contents: read    # Required: checkout
  pull-requests: write  # Required: post plan comments
```

---

## Workflow File Structure

```
.github/
└── workflows/
    ├── terraform-plan.yml       ← Runs on PR, comments plan diff
    ├── terraform-apply.yml      ← Runs on merge to main, requires approval
    └── drift-detection.yml      ← Daily cron, opens Issue on drift
```

---

## Security Model

| Risk | Mitigation |
|------|-----------|
| Leaked static AWS keys | ✅ No static keys exist — OIDC only |
| Unauthorized apply from fork | ✅ OIDC trust scoped to `repo:srujantata/*` |
| Accidental destroy | ✅ Manual approval gate on `terraform-apply.yml` |
| Drift goes unnoticed | ✅ Daily drift detection opens GitHub Issue |
| Overly broad IAM permissions | ✅ `TerraformStateAccess` policy scoped to state bucket + EKS actions only |

---

## Integration with infra-prompt-engine

The [infra-prompt-engine](https://github.com/srujantata/infra-prompt-engine) generates Terraform and opens PRs programmatically. When a PR is opened against `aws-eks-platform`:

```
User: "Add a Redis cache to POC env"
        ↓
infra-prompt-engine generates main.tf + variables.tf + outputs.tf
        ↓
Opens PR: claude/infra-redis-cache-1716045600
        ↓
terraform-plan.yml fires automatically
        ↓
Plan posted as PR comment
        ↓
Human reviews + merges
        ↓
terraform-apply.yml fires → AWS resources created
```

---

## Related Repos

| Repo | Purpose |
|------|---------|
| [aws-eks-platform](https://github.com/srujantata/aws-eks-platform) | EKS cluster Terraform (uses these workflows) |
| [infra-prompt-engine](https://github.com/srujantata/infra-prompt-engine) | AI prompt → opens PRs that trigger these workflows |
| [devops-toolchain-helm](https://github.com/srujantata/devops-toolchain-helm) | Helm values — deployed by these workflows via ArgoCD |
| [dr-failover-runbook](https://github.com/srujantata/dr-failover-runbook) | DR activation workflow (planned) |

---

## Skills Demonstrated

`GitHub Actions` · `OIDC` · `Zero-trust CI/CD` · `AWS IAM` · `Terraform automation` · `DevSecOps` · `Reusable workflows` · `Environment protection gates` · `Drift detection` · `No long-lived credentials`
