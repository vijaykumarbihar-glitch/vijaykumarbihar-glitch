# DevOps & Enterprise Azure Architecture Handbook

> A practical, production-grade reference handbook for **DevOps Engineering**, **Enterprise Azure Landing Zones (CAF)**, **Terraform Automation**, **Azure DevSecOps Pipelines**, **100+ Application Cloud Migrations**, **FinOps**, **BCDR**, **Azure Monitor KQL**, and **Vendor & Delivery Governance**.

---

## Table of Contents

1. [Cloud Adoption Framework (CAF) Strategy](#1-cloud-adoption-framework-caf-strategy)
2. [Tenant, Entra ID & Management Group Hierarchy](#2-tenant-entra-id--management-group-hierarchy)
3. [Hub-and-Spoke Networking, IPAM & CIDR Design](#3-hub-and-spoke-networking-ipam--cidr-design)
4. [Defense-in-Depth Security Controls](#4-defense-in-depth-security-controls)
5. [Terraform Landing Zone & Drift Detection](#5-terraform-landing-zone--drift-detection)
6. [Azure Repos & Trunk-Based DevSecOps Pipelines](#6-azure-repos--trunk-based-devsecops-pipelines)
7. [100+ Application Cloud Migration Runbook](#7-100-application-cloud-migration-runbook)
8. [FinOps Cost Optimization Playbook](#8-finops-cost-optimization-playbook)
9. [Backup, Disaster Recovery & High Availability (BCDR)](#9-backup-disaster-recovery--high-availability-bcdr)
10. [Azure Monitor & KQL Observability Toolkit](#10-azure-monitor--kql-observability-toolkit)
11. [Vendor Management, RFP/RFI & Escalation Governance](#11-vendor-management-rfprfi--escalation-governance)
12. [Transitions, RACI Matrix & Team Upskilling](#12-transitions-raci-matrix--team-upskilling)

---

## 1. Cloud Adoption Framework (CAF) Strategy

All multi-subscription cloud transformations (100+ applications across **Dev, UAT, and Production**, hybrid on-premises datacenter + cloud) are organized around the **six Microsoft CAF pillars**:

| CAF Phase | Core Objectives | Key DevOps Deliverables |
| :--- | :--- | :--- |
| **Plan** | Business case, workload discovery, rationalization, wave plan | App inventory, dependency map, migration strategy, TCO baseline |
| **Ready** | Foundation architecture, landing zones, hybrid connectivity | Entra ID, MG hierarchy, Hub-and-Spoke CIDR, Terraform Landing Zone |
| **Adopt** | Repeatable wave-based migration & modernization | Custom data middleware scripts, Dev → UAT → Prod cutover, hypercare |
| **Govern** | Guardrails, compliance, cost discipline, lifecycle | Azure Policy & initiatives, exemption workflow, subscription onboarding/offboarding |
| **Secure** | Zero-trust & defense-in-depth across layers | RBAC least privilege, Firewall/UDR, Private Endpoints, Defender for Cloud, secret scanning |
| **Manage** | Day-2 SRE operations, observability, resilience | Azure Monitor alerts/KQL, LRS/ZRS/GRS backup, RTO/RPO drills, drift detection |

**12 Non-Functional Quality Attributes:**
`Scalable` · `Robust` · `Secure` · `Reliable` · `Portable` · `Governed` · `Highly Available` · `Cost-Optimized` · `Backed Up` · `Monitored` · `Compliant` · `Automated`

---

## 2. Tenant, Entra ID & Management Group Hierarchy

### Recommended Hierarchy

```text
Tenant Root Group
├── Platform MG
│   ├── Identity Subscription          (Entra ID integration, AD DS / Domain Controllers if required)
│   ├── Management Subscription        (Log Analytics, Azure Monitor, Automation, Recovery Vault policies)
│   └── Connectivity Subscription      (Hub VNet, Azure Firewall, ExpressRoute/VPN Gateway, Private DNS)
├── Landing Zones / Application MG
│   ├── Production MG                  (App subscriptions — Prod, strict change & DR policies)
│   ├── UAT / Pre-Prod MG              (App subscriptions — UAT, parity testing)
│   └── Development MG                 (App subscriptions — Dev, auto-shutdown & cost limits)
├── Sandbox MG                         (Isolated experimentation, hard spend limits, no prod connectivity)
└── Decommissioned MG                  (Quarantine state before final subscription cancellation/offboarding)
```

### Identity & Governance Best Practices
- **Microsoft Entra ID**: Manage access strictly through **security groups** (never direct user RBAC assignments). Use role-aligned groups (`grp-lz-platform-ops`, `grp-app-prod-readers`, `grp-tf-pipeline-spn`).
- **Least Privilege**: Separate duties between Platform Team, Security/Governance Team, Application Teams, and External Vendors.
- **Tenant & Subscription Boundaries**: Dedicated subscriptions per environment (`Dev`, `UAT`, `Prod`) and workload criticality to isolate blast radius, quotas, billing, and RBAC.
- **Azure Policy & Initiatives**: Assign initiatives at the Management Group level (allowed regions, required tags, enforce Private Endpoints, block public IPs, enforce diagnostic settings, Defender for Cloud plans).
- **Policy Exemptions Process**:
  1. Written business & technical justification
  2. Compensating security controls documented
  3. Time-bound expiry date (auto-review required)
  4. Approved by Cloud Governance & Security sign-off
- **Subscription Onboarding / Offboarding**:
  - *Onboarding*: Vending via Terraform → MG placement → RBAC groups → Policy assignment → Hub peering → Budget alert → Diagnostic baseline.
  - *Offboarding*: Dependency check → Final backup snapshot → Remove peering/DNS/RBAC → Move to `Decommissioned MG` → Tag retention window → Cancel subscription.

---

## 3. Hub-and-Spoke Networking, IPAM & CIDR Design

### Sample Non-Overlapping IPAM Plan

| Segment | CIDR Block | Purpose |
| :--- | :--- | :--- |
| **On-Premises Datacenter** | `10.0.0.0/12` *(assessed pre-design)* | Legacy DC workloads, branch offices — verified zero overlap |
| **Azure Hub VNet (Primary)** | `10.16.0.0/22` | Firewall (`AzureFirewallSubnet`), `GatewaySubnet`, Bastion, DNS Resolver |
| **Azure Hub VNet (Secondary DR)** | `10.17.0.0/22` | Regional DR hub mirroring inspection & shared connectivity |
| **Prod Spoke VNets** | `10.20.0.0/16` (sliced `/24`–`/22`) | Workload subnets, VMSS, Private Endpoint subnets |
| **UAT Spoke VNets** | `10.30.0.0/16` (sliced `/24`–`/22`) | Pre-prod parity workloads & Private Endpoints |
| **Dev Spoke VNets** | `10.40.0.0/16` (sliced `/24`–`/22`) | Non-prod dev workloads & Private Endpoints |

### Core Networking Controls
- **On-Premises CIDR Assessment**: Audit existing DC routes, VPN tunnels, overlapping RFC1918 ranges, and future growth before carving Azure VNets.
- **Hub VNet Best Practices**: Dedicated subnets for Azure Firewall, GatewaySubnet (VPN/ExpressRoute), Azure Bastion, and shared management services.
- **Spoke Peering & Transitivity**: Direct Hub ↔ Spoke peering only (no uncontrolled spoke-to-spoke mesh). Force cross-spoke and egress traffic through the Hub Firewall via **UDRs** (`0.0.0.0/0 → Firewall Private IP`).
- **Centralized Inspection & Controlled Egress**: Application rules (FQDN allow-lists), network rules, threat intelligence, and SNAT/egress logging to Log Analytics.
- **Private DNS Zones & Private Endpoints**: Centralize Private DNS Zones in the Connectivity/Hub subscription, linked to spokes via auto-resolution policies, disabling public network access on PaaS resources.
- **Hybrid Connectivity**: Primary **ExpressRoute** circuit for deterministic latency/throughput + redundant **VPN Gateway** failover (or dual ExpressRoute circuits).

---

## 4. Defense-in-Depth Security Controls

| Layer | Security Controls |
| :--- | :--- |
| **Identity** | Entra ID group-based RBAC, least-privilege access, scoped pipeline service principals, periodic access reviews, zero standing vendor admin |
| **Networking** | Hub-and-Spoke isolation, Azure Firewall centralized inspection, UDR forced tunneling, controlled egress, NSGs per subnet, Private Endpoints, Private DNS Zones |
| **Governance** | Management Group hierarchy, Azure Policy & initiatives, Microsoft Defender for Cloud baselines, auditable policy exemptions, resource tagging compliance |
| **Compute & IaC** | Hardened VM/VMSS images, secure custom data middleware scripts (no plaintext secrets), encrypted disks & Terraform state, secret scanning, IaC static analysis |

---

## 5. Terraform Landing Zone & Drift Detection

### Engineering Standards
- **Remote State Security**:
  - Dedicated Azure Storage Account backend with private endpoint access
  - **Least-privilege RBAC** (pipeline identity only; humans read-only or break-glass)
  - **Encryption at rest** (SSE / Customer-Managed Keys) + TLS 1.2+ in transit
  - State locking & blob versioning enabled for safe recovery
- **Reusable Modules**: Version-pinned modules for `management-groups`, `hub-vnet`, `spoke-vnet`, `firewall-rules`, `private-dns`, `policy-assignments`, `vmss`, and `monitoring`.
- **Pre-Apply Quality Gates**:
  - `terraform fmt -check` & `terraform validate`
  - **Linting**: `tflint`
  - **Security & Policy Scanning**: `checkov` / `tfsec`
  - **Secret Scanning**: `gitleaks` / `detect-secrets`
  - **Automated Testing**: `terraform test` / Terratest
  - **Cost Estimation**: `infracost` diff comment on PRs
  - **Manual Approvals**: Mandatory Environment approval gate before `apply` on UAT & Prod
- **Middleware Bootstrapping**: Standardized cloud-init / **custom data scripts** for idempotent middleware configuration, agent installation, and OS hardening.

### Automated Drift Detection Pipeline (Azure DevOps YAML Pattern)

```yaml
trigger: none
schedules:
  - cron: "0 2 * * *"
    displayName: "Nightly Terraform Drift Detection"
    branches:
      include:
        - main
    always: true

pool:
  vmImage: ubuntu-latest

steps:
  - task: AzureCLI@2
    displayName: "Terraform Init & Detailed ExitCode Plan"
    inputs:
      azureSubscription: "$(AZURE_SERVICE_CONNECTION)"
      scriptType: bash
      scriptLocation: inlineScript
      inlineScript: |
        terraform init -input=false
        terraform plan -detailed-exitcode -no-color -out=drift.tfplan
        EXIT_CODE=$?
        if [ $EXIT_CODE -eq 2 ]; then
          echo "##vso[task.logissue type=warning]Infrastructure drift detected!"
          echo "##vso[task.setvariable variable=DRIFT_FOUND]true"
        elif [ $EXIT_CODE -eq 1 ]; then
          echo "##vso[task.logissue type=error]Terraform plan failed."
          exit 1
        else
          echo "No drift detected. State matches live Azure environment."
        fi
```

---

## 6. Azure Repos & Trunk-Based DevSecOps Pipelines

### Branching Strategy & Policies
- **Trunk-Based Development**: `main` is always deployable; engineers work on **short-lived feature branches** (`feat/hub-dns`, `fix/udr-route`) merged via Pull Request within 1–2 days.
- **Azure Repos Branch Policies on `main`**:
  - Delete `main` **disabled** (force-push blocked)
  - **Pull Request mandatory** for all changes
  - **Required / Maximum reviewer checks** & reset approvals on new pushes
  - **`CODEOWNERS`** automatic reviewer routing by folder (`modules/networking/`, `policies/`, `environments/prod/`)
  - Linked work items & passing CI build validation required before merge

### Modular Pipeline Template Flow

```text
[1] Validate & Test (Parallel Jobs)
    ├── Format & Validate (terraform fmt / validate)
    ├── Static Linting (tflint)
    ├── Secret Scanning (gitleaks)
    ├── IaC Security Scan (checkov)
    └── Cost Estimation (infracost)
            │
            ▼
[2] Build
    └── Generate & publish immutable tfplan artifact
            │
            ▼
[3] Deployment (Environment Gates)
    ├── Dev (Auto or lightweight approval)
    ├── UAT (Peer + QA Lead approval)
    └── Prod (CAB / Architecture Lead manual approval)
            │
            ▼
[4] Apply
    └── Apply verified plan artifact (no drift re-plan surprise)
            │
            ▼
[5] Rollback (On Failure)
    └── Restore previous known-good tag / state version + incident alert
```

---

## 7. 100+ Application Cloud Migration Runbook

### Phase Breakdown
1. **Discovery**: Automated dependency mapping, server inventory, network flows, licenses, storage, RTO/RPO requirements.
2. **Assessment**: Cloud readiness scoring, CIDR overlap check, compatibility, migration pattern selection (Rehost, Replatform, Refactor, Retire, Retain).
3. **Readiness**: Landing zone provisioned, ExpressRoute/VPN validated, RBAC groups active, backup vaults ready, runbooks signed off.

### Checklists

#### Pre-Migration Checklist
- [ ] Application owner, technical lead, and vendor sign-off completed
- [ ] Target subscription, spoke VNet, UDRs, NSGs, firewall rules, and Private Endpoints validated
- [ ] Full source backup verified and rollback plan tested
- [ ] DNS TTL lowered ahead of cutover window
- [ ] Monitoring alerts, dashboards, and escalation contacts configured
- [ ] Cutover communication sent to stakeholders

#### During-Migration (Cutover) Checklist
- [ ] Change freeze verified; delta sync / final backup initiated
- [ ] Workload deployed / replicated to target Azure environment
- [ ] Middleware custom data scripts & configuration parameters verified
- [ ] Firewall / Private DNS / ExpressRoute connectivity validated
- [ ] Smoke tests, integration tests, and security sanity checks passed
- [ ] Go / No-Go gate confirmed by Business & Technical Lead
- [ ] DNS / traffic cutover executed (rollback trigger timer monitored)

#### Post-Migration & Hypercare Checklist
- [ ] End-to-end functional & performance monitoring confirmed in Azure Monitor
- [ ] Backup jobs running cleanly with target LRS/ZRS/GRS retention
- [ ] Defender for Cloud secure score & policy compliance verified
- [ ] Idle staging/temporary migration resources cleaned up (FinOps)
- [ ] Hypercare daily stand-ups closed & zero P1/P2 defects open
- [ ] Documentation, runbooks, and RACI handed over to Operations (KT complete)

---

## 8. FinOps Cost Optimization Playbook

| Optimization Lever | Concrete Action | Cadence |
| :--- | :--- | :--- |
| **Idle Resources** | Identify and decommission unutilized VMs, NICs, Public IPs, Load Balancers | Weekly / Monthly |
| **Unattached Disks** | Snapshot (if required) and delete orphaned managed disks | Monthly |
| **Oversized Compute** | Rightsize SKUs based on 30-day CPU/Memory/IOPS telemetry | Monthly |
| **Log Ingestion Tuning** | Filter noisy logs, drop unused tables, route cold logs to Basic/Archive tiers | Monthly |
| **VM Auto-Shutdown / Start** | Enforce schedules on Dev/UAT VMs outside business hours | Automated Daily |
| **Reserved Capacity** | Commit steady-state Prod workloads to 1-yr / 3-yr Reservations or Savings Plans | Quarterly |
| **Backup Retention** | Align snapshot/vault retention strictly to compliance tier (avoid over-retention) | Quarterly |

---

## 9. Backup, Disaster Recovery & High Availability (BCDR)

| Tier | Workload Type | Storage Redundancy | Compute HA | Region Topology | Target RTO | Target RPO |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 1 (Critical)** | Core revenue / mission-critical Prod | **GRS / GZRS** | **VMSS** across AZs | Primary + Secondary Region | Minutes – 1 hr | Minutes |
| **Tier 2 (Important)** | Standard Prod line-of-business apps | **ZRS** (+ cross-region backup) | **VMSS** / Multi-VM | Primary + Warm DR | 1 – 4 hrs | 15 – 60 min |
| **Tier 3 (Non-Critical)** | Internal tools / UAT / Dev | **LRS** | Single VM / Auto-schedule | Primary Region only | 8 – 24 hrs | Daily |

*Always validate actual RTO/RPO through scheduled DR failover drills — never rely solely on architecture diagrams.*

---

## 10. Azure Monitor & KQL Observability Toolkit

Ready-to-use **Azure Resource Graph** & **Log Analytics KQL** queries for day-2 DevOps & FinOps visibility:

### Find Unattached Managed Disks (Azure Resource Graph)
```kusto
Resources
| where type == "microsoft.compute/disks"
| where properties.diskState == "Unattached"
| project name, resourceGroup, subscriptionId, location, diskSizeGB = properties.diskSizeGB, sku = sku.name
| order by diskSizeGB desc
```

### Top Log Analytics Tables Driving Ingestion Cost (Log Analytics)
```kusto
Usage
| where TimeGenerated > ago(30d) and IsBillable == true
| summarize TotalGB = round(sum(Quantity) / 1024, 2) by DataType
| order by TotalGB desc
| take 15
```

### Azure Firewall Denied Egress / Traffic Drops (Log Analytics)
```kusto
AZFWNetworkRule
| where TimeGenerated > ago(24h) and Action == "Deny"
| summarize DeniedCount = count() by SourceIp, DestinationIp, DestinationPort, Protocol
| order by DeniedCount desc
| take 20
```

### Azure Policy Compliance Failures / Non-Compliant Resources (Azure Resource Graph)
```kusto
PolicyResources
| where type == "microsoft.policyinsights/policystates"
| where properties.complianceState == "NonCompliant"
| summarize NonCompliantCount = count() by policyDefinition = tostring(properties.policyDefinitionName), subscriptionId
| order by NonCompliantCount desc
```

---

## 11. Vendor Management, RFP/RFI & Escalation Governance

### Procurement & Technical Evaluation
- **RFP / RFI Leadership**: Define clear architectural, security, automation, and SLA requirements.
- **Technical Evaluation Matrix** (sample weighting):

| Evaluation Area | Weight | What Is Scored |
| :--- | :---: | :--- |
| Architecture Capabilities (CAF, Hub-Spoke, Hybrid) | 30% | Proven multi-subscription Azure patterns & CIDR/DR depth |
| IaC & DevSecOps Automation (Terraform, Pipelines) | 25% | Reusable modules, drift detection, security gates, rollback |
| Migration Execution & Hypercare | 20% | Wave methodology, checklists, zero-surprise cutovers |
| Security, Compliance & Least Privilege | 15% | RBAC discipline, policy-as-code, exemption governance |
| Commercial Proposal & Payment Milestones | 10% | Transparent pricing, milestone alignment, SLA penalties |

### Delivery Governance & Contract Controls
- **Task Assignment Baseline**: Every sprint task defines **Scope, Deliverables, Acceptance Criteria, Dependencies, Risks, Commercials, Accountability, and SOW mapping**.
- **Access Hygiene**: Vendors receive **least-privilege, time-bound** environment access — zero shared credentials or permanent Owner roles.
- **Cadence**: Weekly Delivery Reviews · Sprint Retrospectives · Formal **Deliverable Sign-Off** · **Milestone-Based Payments** tied strictly to accepted artifacts.

### Escalation Matrix Template

| Level | Trigger | Owner | Response SLA |
| :---: | :--- | :--- | :--- |
| **L1** | Minor config issue / sprint blocker | Vendor Technical Lead & Internal DevOps Lead | 4 business hours |
| **L2** | Missed milestone / repeated CI or migration defect | Engagement Manager & Cloud Architect | 2 business hours |
| **L3** | Security incident / Prod cutover risk / SLA breach | Vendor Account Director & Internal IT Head | 30 minutes |
| **L4** | Contract / SOW dispute or critical escalation | Executive Steering Committee | Immediate |

---

## 12. Transitions, RACI Matrix & Team Upskilling

### Sample RACI Matrix (Migration & Landing Zone)

| Activity | Cloud Architect / Lead | DevOps Team | Security & Governance | Vendor Partner | App Owners |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Tenant / MG & Hub-Spoke Design | **A / R** | C | C | I | I |
| Terraform Landing Zone & Drift CI | **A** | **R** | C | R *(scoped)* | I |
| Policy Exemptions & RBAC Reviews | C | I | **A / R** | I | C |
| App Migration Execution & Cutover | **A** | **R** | C | **R** | C |
| Validation & Business Sign-Off | I | C | I | I | **A / R** |
| Documentation Handover & KT | **A** | **R** | C | **R** | C |

*(**R** = Responsible · **A** = Accountable · **C** = Consulted · **I** = Informed)*

### Team Management & New Initiatives
- **Documentation Handover**: Runbooks, architecture diagrams, IPAM sheets, KQL dashboards, and rollback guides stored in version control.
- **Structured KT Sessions**: Shadowing → Reverse-shadowing → Independent operational sign-off.
- **Team Upskilling**: Hands-on enablement in Terraform modules, trunk-based DevSecOps, KQL observability, and FinOps governance.
- **Talent Building**: Conducting **senior-level technical interviews** aligned to real-world landing zone, migration, security, and SRE scenarios.
