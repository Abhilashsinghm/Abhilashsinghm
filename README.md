# Hi, I'm Abhilash Singh — Senior Azure Cloud & DevSecOps Engineer

**10+ years** designing, automating, and securing enterprise cloud infrastructure across **Microsoft Azure**, **Terraform**, **Azure DevOps**, and **GitHub Actions**.

I specialize in turning fragile, manual infrastructure into **repeatable, policy-driven, and audit-ready Azure platforms**—bridging Platform Engineering, Infrastructure as Code (IaC), and DevSecOps so engineering teams ship faster without compromising security.

---

### What I Architect & Deliver

- **Azure Landing Zones & Cloud Foundations:** Hub-and-spoke networking, Private Endpoints, Azure Bastion, RBAC, Azure Policy guardrails, and multi-subscription governance.
- **Terraform at Scale:** Modular, strictly typed, DRY IaC repositories with remote state locking, OIDC / Managed Identity authentication, and multi-environment promotion (`dev` -> `stage` -> `prod`).
- **Enterprise CI/CD & Golden Paths:** Reusable Azure DevOps YAML pipelines and GitHub Actions workflows with plan/apply separation, manual approval gates, and zero-downtime deployment patterns.
- **DevSecOps & Shift-Left Security:** Automated secret scanning (`gitleaks`), IaC security & lint gates (`tfsec`, `trivy`, `tflint`), container hardening, and Azure Key Vault RBAC integration.
- **Linux, Networking & Cloud Platforms:** Production Linux administration, VNet/NSG micro-segmentation, reverse proxies (Nginx), Docker containerization, and Kubernetes (AKS) platform operations.

---

### Core Technical Stack

| Domain | Technologies & Practices |
| :--- | :--- |
| **Cloud & Landing Zones** | Microsoft Azure, Azure Landing Zones (CAF), VNets, Hub-Spoke, Private Link, Azure Bastion, Key Vault, App Service, ACR, AKS |
| **IaC & Configuration** | Terraform (HCL), Reusable Modules, Remote State (Azure Storage), `tflint`, `tfsec`, `terraform-docs` |
| **CI/CD & Platform** | Azure DevOps Pipelines, GitHub Actions, Docker, Nginx, GitOps |
| **Security & Governance** | DevSecOps, Azure RBAC, Managed Identities, Azure Policy, `gitleaks`, Least-Privilege Networking |
| **OS & Networking** | Linux (Ubuntu/RHEL), TCP/IP, DNS, TLS, Subnets/NSGs, Firewalls, Load Balancing |

---

### Featured Repositories

- **[nextops-infra](https://github.com/Abhilashsinghm/nextops-infra)** — Modular Terraform Azure infrastructure with Key Vault RBAC, Bastion-only SSH, tier-segmented NSGs, remote state backend, and security-gated CI/CD (`tfsec`, `tflint`, `trivy`, `gitleaks`).
- **[docker-project](https://github.com/Abhilashsinghm/docker-project)** — Hardened multi-container stack (unprivileged Nginx + non-root Node.js microservice) with read-only rootfs, internal network isolation, Hadolint, Trivy image scanning, and Gitleaks CI.
- **[nextops-dashboard](https://github.com/Abhilashsinghm/nextops-dashboard)** — TypeScript/React industrial operations dashboard containerized with non-root Nginx Docker + automated DevSecOps CI.

---

### Engineering Principles

1. **Security belongs in the first commit** — identity (OIDC / Managed Identity), network isolation, and secret hygiene are non-negotiable.
2. **If it is deployed twice, it belongs in a module or template** — consistency and self-service golden paths beat manual heroics.
3. **Documentation is part of the deliverable** — architecture diagrams, threat assumptions, and runbooks matter as much as code.

---

### Connect

- **Email:** abhilashsingh.metro@gmail.com
- **GitHub:** [github.com/Abhilashsinghm](https://github.com/Abhilashsinghm)
- **Location:** India | Open to Senior / Principal DevOps, Platform Engineering & Cloud Architect roles
