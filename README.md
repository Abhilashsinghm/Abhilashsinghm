<div align="center">

<img src="./assets/banner.svg" alt="Abhilash Singh — Senior DevSecOps and Azure Platform Engineer" width="100%" />

<p>
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2800&pause=1100&color=38BDF8&center=true&vCenter=true&width=780&lines=Senior+DevOps+%2F+DevSecOps+Engineer+%7C+10%2B+Years;Azure+Landing+Zones+%7C+Governance+%7C+Zero-Trust;Terraform+Infrastructure+%7C+Reusable+Platform+Modules;Azure+DevOps+Pipelines+%7C+GitHub+Actions+%7C+DevSecOps;Cloud+Automation+%7C+Platform+Engineering+%7C+NextOps" alt="Senior DevOps, Azure, Terraform, platform engineering, and DevSecOps" />
</p>

<p>
  <a href="mailto:abhilashsingh.metro@gmail.com"><img src="https://img.shields.io/badge/Email-Contact%20me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Abhilash" /></a>
  <a href="https://github.com/Abhilashsinghm?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Featured%20work-161B22?style=for-the-badge&logo=github&logoColor=white" alt="Browse GitHub repositories" /></a>
  <img src="https://komarev.com/ghpvc/?username=Abhilashsinghm&label=PROFILE%20VIEWS&color=0078D4&style=for-the-badge" alt="Profile views" />
  <img src="https://img.shields.io/badge/Availability-Open%20to%20Senior%20%2F%20Lead%20roles-16803C?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Open to senior and lead roles" />
</p>

<p>
  <a href="https://azure.microsoft.com/"><img src="https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Microsoft Azure" /></a>
  <a href="https://azure.microsoft.com/products/devops/"><img src="https://img.shields.io/badge/Azure%20DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white" alt="Azure DevOps" /></a>
  <a href="https://developer.hashicorp.com/terraform"><img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform" /></a>
  <img src="https://img.shields.io/badge/Platform%20Engineering-1D4ED8?style=flat-square&logo=kubernetes&logoColor=white" alt="Platform Engineering" />
  <a href="https://github.com/features/actions"><img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" /></a>
  <img src="https://img.shields.io/badge/DevSecOps-0F766E?style=flat-square&logo=shieldsdotio&logoColor=white" alt="DevSecOps" />
</p>

> **I build secure, automated Azure platforms that make delivery more reliable for engineering teams** — from landing-zone foundations and Terraform modules to governed CI/CD and container security.

</div>

---

## Profile

I am a **Senior DevOps / DevSecOps Engineer with 10+ years of experience**, focused on Microsoft Azure, infrastructure automation, CI/CD, cloud security, Linux, and networking. My work brings platform engineering principles into practice: reusable infrastructure, secure-by-default patterns, clear operational guardrails, and delivery paths teams can use consistently.

My current portfolio centers on the **NextOps project**: Terraform-based Azure infrastructure, Azure DevOps and GitHub Actions pipelines, a containerized operations dashboard, and practical DevSecOps controls.

| Focus | Areas of practice |
| :--- | :--- |
| **Azure platform** | Landing zones, management groups, subscription boundaries, hub-and-spoke networking, Azure Policy, RBAC, Key Vault |
| **Infrastructure & automation** | Terraform, reusable modules, typed contracts, remote state, PowerShell, Bash |
| **Delivery engineering** | Azure DevOps Pipelines, GitHub Actions, CI/CD templates, approval-gated deployments, immutable plan-to-apply |
| **DevSecOps** | Gitleaks, Trivy, tfsec, TFLint, Hadolint, container hardening, shift-left security |
| **Runtime & operations** | Linux, Docker, Kubernetes / AKS, Nginx, network segmentation, monitoring and operational documentation |

### Engineering principles

- **Secure from the first commit:** Prefer managed identity or OIDC, least privilege, private connectivity, and automated secret detection over static credentials and late-stage fixes.
- **Golden paths over repeated manual work:** Make repeatable infrastructure and delivery patterns versioned, reviewable, and reusable.
- **Operations are part of the design:** Document architecture decisions, module contracts, deployment controls, and recovery expectations alongside implementation.

---

## Featured engineering work

| Project | Focus | What it demonstrates |
| :--- | :--- | :--- |
| ☁️ [**nextops-infra**](https://github.com/Abhilashsinghm/nextops-infra) | **Azure · Terraform · Platform Engineering** | Modular Azure network, compute, and Key Vault infrastructure; segmented workload tiers and Bastion-scoped administration; GitHub Actions quality/security checks plus an Azure DevOps pipeline with an approval-gated Terraform plan/apply flow. [![Terraform CI](https://github.com/Abhilashsinghm/nextops-infra/actions/workflows/terraform-ci.yml/badge.svg)](https://github.com/Abhilashsinghm/nextops-infra/actions/workflows/terraform-ci.yml) |
| 🖥️ [**nextops-dashboard**](https://github.com/Abhilashsinghm/nextops-dashboard) | **NextOps · App delivery · Cloud automation** | TypeScript, React, and Vite operations dashboard packaged in a multi-stage, non-root Nginx image; GitHub Actions checks and Azure deployment workflow. [![DevSecOps CI](https://github.com/Abhilashsinghm/nextops-dashboard/actions/workflows/devsecops-ci.yml/badge.svg)](https://github.com/Abhilashsinghm/nextops-dashboard/actions/workflows/devsecops-ci.yml) |
| 🐳 [**docker-project**](https://github.com/Abhilashsinghm/docker-project) | **Container security · DevSecOps** | Nginx reverse proxy and Node.js 22 service on an isolated internal network, with non-root execution, read-only filesystems, dropped capabilities, tests, Hadolint, Trivy, and Gitleaks. [![Docker DevSecOps CI](https://github.com/Abhilashsinghm/docker-project/actions/workflows/docker-devsecops-ci.yml/badge.svg)](https://github.com/Abhilashsinghm/docker-project/actions/workflows/docker-devsecops-ci.yml) |

### Engineering playbooks

| Guide | Coverage |
| :--- | :--- |
| [**Azure Landing Zone & CAF Playbook**](./AZURE_LANDING_ZONE_PLAYBOOK.md) | Management-group boundaries, hub-and-spoke guardrails, private connectivity, and Azure Policy baseline |
| [**Enterprise Terraform Standards**](./TERRAFORM_ENTERPRISE_STANDARDS.md) | Typed module contracts, remote state, workload identity, immutable plans, and drift detection |
| [**DevSecOps CI/CD Blueprint**](./DEVSECOPS_PIPELINE_BLUEPRINT.md) | Shift-left security and quality gates, controlled deployment, and hardened container practices |

---

## Azure platform architecture

The following diagrams summarize the patterns documented and demonstrated in the playbooks and project repositories.

### Landing zone and governance

Designed around the **Microsoft Cloud Adoption Framework (CAF)**, separating shared platform services from workload landing zones:

```mermaid
graph TD
    Root[Entra ID Tenant Root Group] --> Platform[Platform Management Group]
    Root --> LandingZones[Landing Zones Management Group]
    Root --> Sandbox[Sandbox Management Group]

    Platform --> Conn[Connectivity Subscription<br/>Hub VNet, Firewall, Bastion, Private DNS]
    Platform --> Ident[Identity Subscription<br/>Entra ID Governance, Key Vault, RBAC / PIM]
    Platform --> Mgmt[Management Subscription<br/>Log Analytics, Azure Monitor, Defender for Cloud]

    LandingZones --> Corp[Corp Workloads<br/>Private Endpoints]
    LandingZones --> Online[Online Workloads<br/>WAF / Front Door]
    Corp --> Prod[Production]
    Corp --> NonProd[Development / Staging]
```

### Hub-and-spoke network security

Centralized ingress and controlled administration; workload tiers are segmented, with private data services:

```mermaid
graph TB
    Internet((Internet)) -->|HTTPS 443 / WAF| HubFW

    subgraph Hub[Hub VNet]
        HubFW[Azure Firewall / Ingress]
        Bastion[Azure Bastion]
        PrivDNS[Private DNS Zones]
    end

    subgraph Spoke[Workload Spoke VNet]
        FE[Frontend subnet<br/>HTTPS ingress]
        BE[Backend subnet<br/>No public IP]
        DB[Data subnet<br/>Private endpoints]
    end

    HubFW -->|Inspected traffic| FE
    Bastion -.->|Controlled administration| FE
    Bastion -.->|Controlled administration| BE
    FE -->|Application traffic| BE
    BE -->|Private Link| DB
    DB -.-> PrivDNS
```

### DevSecOps delivery path

The pipeline pattern combines parallel quality and security checks with a reviewed, approval-gated deployment:

```mermaid
graph LR
    PR[Pull request] --> Gates

    subgraph Gates[Shift-left quality and security gates]
        Secret[Gitleaks]
        Lint[Terraform fmt / TFLint / Hadolint]
        Scan[Trivy / tfsec]
        Tests[Tests and validation]
    end

    Gates --> Plan[Validate and create Terraform plan]
    Plan --> Review[Review and approval]
    Review --> Apply[Apply the reviewed plan]
```

### Security controls in layers

| Layer | Representative controls |
| :--- | :--- |
| **Identity & access** | Managed identity / OIDC, RBAC, Key Vault, no hardcoded credentials |
| **Network** | No internet-exposed SSH/RDP, Bastion-scoped administration, private backend/data tiers |
| **Build & delivery** | Gitleaks, Trivy / tfsec, TFLint, Hadolint, protected deployment approvals |
| **Container runtime** | Non-root users, read-only filesystems, dropped Linux capabilities, isolated networks |

<details>
<summary><strong>Example: typed Terraform Key Vault contract</strong></summary>

```hcl
terraform {
  required_version = ">= 1.9.0"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
  backend "azurerm" {}
}

variable "kv" {
  description = "Hardened Azure Key Vault configuration."
  type = map(object({
    name                       = string
    location                   = string
    resource_group_name        = string
    purge_protection_enabled   = optional(bool, true)
    soft_delete_retention_days = optional(number, 90)
    rbac_authorization_enabled = optional(bool, true)
    network_acl_default_action = optional(string, "Deny")
  }))

  validation {
    condition = alltrue([
      for vault in values(var.kv) :
      vault.soft_delete_retention_days >= 7 && vault.soft_delete_retention_days <= 90
    ])
    error_message = "soft_delete_retention_days must be between 7 and 90."
  }
}
```

</details>

---

## Tools & technologies

<p>
  <img src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure" />
  <img src="https://img.shields.io/badge/Azure%20Landing%20Zones-005BA1?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure Landing Zones" />
  <img src="https://img.shields.io/badge/Azure%20DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white" alt="Azure DevOps" />
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>
<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Kubernetes%20%2F%20AKS-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes and AKS" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash" />
</p>
<p>
  <img src="https://img.shields.io/badge/Trivy-1904DA?style=for-the-badge&logo=aquasecurity&logoColor=white" alt="Trivy" />
  <img src="https://img.shields.io/badge/tfsec-0284C7?style=for-the-badge&logo=terraform&logoColor=white" alt="tfsec" />
  <img src="https://img.shields.io/badge/TFLint-5C4EE5?style=for-the-badge&logo=terraform&logoColor=white" alt="TFLint" />
  <img src="https://img.shields.io/badge/Gitleaks-DC2626?style=for-the-badge&logo=git&logoColor=white" alt="Gitleaks" />
  <img src="https://img.shields.io/badge/Hadolint-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Hadolint" />
</p>

---

## GitHub activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Abhilashsinghm&show_icons=true&include_all_commits=true&theme=tokyonight&hide_border=true&bg_color=091128&title_color=38bdf8&icon_color=34d399&text_color=cbd5e1" alt="GitHub account statistics" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Abhilashsinghm&layout=compact&theme=tokyonight&hide_border=true&bg_color=091128&title_color=38bdf8&text_color=cbd5e1" alt="Most used languages on GitHub" />
</div>

<div align="center">
  <img height="165" src="https://streak-stats.demolab.com?user=Abhilashsinghm&theme=tokyonight&hide_border=true&background=091128&ring=38BDF8&fire=34D399&currStreakLabel=38BDF8" alt="GitHub contribution streak" />
</div>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Abhilashsinghm&bg_color=091128&color=cbd5e1&line=38bdf8&point=34d399&area=true&hide_border=true" alt="GitHub contribution activity graph" width="100%" />
</div>

---

## Connect

Interested in **Azure platform engineering, Terraform, DevSecOps, and cloud automation**? I welcome conversations about senior and lead engineering opportunities.

<p>
  <a href="mailto:abhilashsingh.metro@gmail.com"><img src="https://img.shields.io/badge/Email-abhilashsingh.metro%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Abhilash Singh" /></a>
  <a href="https://github.com/Abhilashsinghm"><img src="https://img.shields.io/badge/GitHub-Abhilashsinghm-161B22?style=for-the-badge&logo=github&logoColor=white" alt="Abhilash Singh on GitHub" /></a>
</p>

<div align="center">
  <sub><strong>Abhilash Singh</strong> · Senior DevOps / DevSecOps Engineer · Azure Platform Engineering</sub>
</div>
