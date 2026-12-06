# Azure Landing Zone & Hub-Spoke Networking Playbook

A practical reference blueprint for designing enterprise-ready **Microsoft Azure Landing Zones** aligned with the **Cloud Adoption Framework (CAF)**.

---

## 1. Management Group & Subscription Boundaries

- **Platform Management Group:** Isolates shared foundational services into dedicated subscriptions:
  - **Connectivity:** Hub VNet, Azure Firewall, Azure Bastion, VPN/ExpressRoute Gateways, Private DNS Zones.
  - **Identity:** Entra ID governance, Privileged Identity Management (PIM), Key Vaults.
  - **Management:** Centralized Log Analytics Workspace, Azure Monitor, Automation, Defender for Cloud.
- **Landing Zones Management Group:** Separates `Corp` (private internal workloads via Private Endpoints) and `Online` (public-facing ingress fronted by WAF/Front Door) across `dev`, `stage`, and `prod` subscriptions.

---

## 2. Hub-and-Spoke Network Guardrails

1. **Non-Overlapping CIDR Allocation:** Dedicated `/20` or `/22` blocks per hub/spoke to prevent peering conflicts across environments and hybrid networks.
2. **Zero Public SSH / RDP:** Administrative access is routed strictly through **Azure Bastion** or JIT access—never `0.0.0.0/0` on ports `22` or `3389`.
3. **Private PaaS Connectivity:** Azure Key Vault, Storage, SQL, and Container Registry accessed over **Private Endpoints** with centralized Private DNS resolution.
4. **Forced Tunneling & Inspection:** Spoke UDRs (`0.0.0.0/0`) route outbound traffic through Azure Firewall for centralized inspection and egress filtering.

---

## 3. Policy-as-Code Baseline

- **Deny:** Public Blob access, unencrypted storage, Key Vaults without purge protection, public IPs on backend subnets.
- **DeployIfNotExists:** Diagnostic settings to Log Analytics, Defender for Cloud onboarding, NSG flow logs.
- **Audit:** Missing mandatory FinOps tags (`environment`, `owner`, `cost_center`, `managed_by`).
