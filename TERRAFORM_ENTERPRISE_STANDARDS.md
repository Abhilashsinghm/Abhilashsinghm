# Enterprise Terraform & IaC Engineering Standards

Standard patterns used to operate **Terraform** safely across multiple teams, subscriptions, and environments.

---

## 1. Module Design Contract

Every reusable module must enforce:
- `versions.tf` pinning `required_version` and `required_providers`.
- Strictly typed `variable.tf` (`object(...)` schemas, `description`, `sensitive = true` for secrets, and `validation` blocks).
- Explicit `output.tf` exporting resource IDs and attributes so downstream modules never hardcode resource names.
- Zero environment-specific literals inside `modules/` (all environment state lives under `env/<env>/`).

---

## 2. Remote State & Identity Security

- **Partial Backend Configuration:** Keep `backend "azurerm" {}` clean in `provider.tf` and inject environment state coordinates (`dev.tfstate`, `stage.tfstate`, `prod.tfstate`) via CI/CD or `-backend-config`.
- **Keyless CI/CD Auth:** Prefer **OIDC / Workload Identity Federation** (`use_oidc = true`) or Managed Identities over long-lived Service Principal secrets.
- **Least-Privilege State Access:** Restrict state storage accounts via firewall/private endpoints and RBAC (`Storage Blob Data Contributor` scoped to automation identities).

---

## 3. Plan-to-Apply Immutability & Drift Detection

1. **Immutable Plan Artifacts:** `PlanStage` runs `terraform plan -out=tfplan` and publishes the artifact; `ApplyStage` downloads and applies that exact reviewed plan after manual approval.
2. **Automated Quality Gates:** `terraform fmt -check -recursive`, `terraform validate`, `tflint --recursive`, `tfsec` / `trivy`, and `gitleaks` run on every PR.
3. **Drift Detection:** Scheduled `terraform plan -detailed-exitcode` alerts platform owners on out-of-band portal changes.
