# github-actions-iac

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=github-actions&logoColor=white)
![OIDC](https://img.shields.io/badge/Auth-OIDC-green)
![License](https://img.shields.io/badge/license-MIT-blue)

Reusable GitHub Actions workflows for Terraform IaC automation. Zero long-lived credentials — all AWS auth via OIDC.

## Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `terraform-plan.yml` | PR | Plans changes, comments diff on PR |
| `terraform-apply.yml` | Push to main | Applies with environment gate |
| `drift-detection.yml` | Cron daily | Detects infra drift from state |

## Skills Demonstrated

`GitHub Actions` · `OIDC` · `DevSecOps` · `Terraform automation` · `Zero-trust CI/CD`

---

> POC config — destroy when done, see [aws-eks-platform/COST.md](../aws-eks-platform/COST.md)
