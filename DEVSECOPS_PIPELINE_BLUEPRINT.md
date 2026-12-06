# Enterprise DevSecOps CI/CD Pipeline Blueprint

Golden-path pipeline architecture for **Azure DevOps Pipelines** and **GitHub Actions** across IaC and containerized workloads.

---

## 1. Shift-Left Pipeline Stages

| Stage | Controls & Tools | Failure Policy |
| :--- | :--- | :--- |
| **1. Secret Hygiene** | `gitleaks` across full commit history & PR diffs | Hard fail on any credential/token match |
| **2. Code & IaC Lint** | `terraform fmt -check`, `tflint`, `hadolint`, `eslint` / `tsc` | Hard fail on format/lint/type errors |
| **3. Security & SAST** | `trivy config` / `tfsec` (IaC), `trivy image` (containers) | Hard fail on `HIGH` / `CRITICAL` findings |
| **4. Build & Speculative Plan** | Multi-stage non-root Docker build / `terraform plan -out=tfplan` | Publishes immutable plan/image artifact |
| **5. Change Approval** | Protected `main` branch + environment manual validation | Required before `stage`/`prod` apply |
| **6. Controlled Deploy** | OIDC deploy + health probe verification | Automated stop/rollback on failed probe |

---

## 2. Container Hardening Checklist

- Pin base images (`node:20.18-alpine3.20`, `nginxinc/nginx-unprivileged:1.27-alpine`).
- Run containers as non-root UID (`USER appuser` / unprivileged image).
- Drop all Linux capabilities (`cap_drop: [ALL]`), enforce `no-new-privileges:true`, and mount root filesystem `read_only: true` with bounded `tmpfs` where required.
- Isolate internal service networks (`internal: true`) so only the reverse proxy exposes an ingress port.
