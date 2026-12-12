# enterprise-cloud-transformation-portfolio
Enterprise Cloud Strategy, Sovereign AWS-Azure Multi-Cloud Landing Zone, Agentic AI Governance &amp; Thought Leadership Portfolio
# Enterprise Cloud Transformation & Sovereign AI Portfolio
**Reference Client:** Meridian Sovereign Financial Group (UK Regulated Financial & Healthcare Enterprise)  
**Target Architecture:** AWS-First Sovereign Landing Zone (`eu-west-2` London) with Hybrid Microsoft Entra ID Federation & Governed Agentic AI  
**Frameworks Applied:** TOGAF ADM | AWS Cloud Adoption Framework (CAF) | AWS Well-Architected Framework | NIST Zero Trust | ISO 27001 | FinOps & ESG Sustainability

---

## Executive Overview
This portfolio demonstrates an end-to-end **Managing Consultant & Lead Cloud Architect** engagement—bridging board-level commercial strategy, multi-cloud workload placement, reproducible Infrastructure as Code (IaC), enterprise Agentic AI governance, and thought-leadership campaign delivery.

### The 4 Integrated Enterprise Flagships

| Flagship | Consulting & Technical Domain | Key Deliverables |
| :--- | :--- | :--- |
| **Flagship 1** | **Enterprise Cloud Strategy, Workload Placement & RFP Pitch** | Reference Client Brief, 7Rs & Multi-Cloud Placement Matrix (AWS vs. Azure vs. GCP), 3-Year FinOps/ESG Business Case, 10-Slide Board Pitch Deck |
| **Flagship 2** | **Sovereign AWS Landing Zone & Hybrid Azure Identity** | Multi-Account AWS Organizations (`Platform`, `Security`, `Workloads`), Preventative SCP Guardrails, Security Hub Multi-Cloud Posture, Entra ID SSO ADR, Terraform IaC |
| **Flagship 3** | **Enterprise Agentic AI & Governance Platform** | Amazon Bedrock RAG + Agentic Workflow Architecture, OWASP LLM & STRIDE Threat Model, PII Redaction & Human-in-the-Loop IAM Guardrails |
| **Flagship 4** | **Practice Campaign & Thought Leadership Whitepaper** | Executive Whitepaper: *"Sovereign, Sustainable, and Secure: Governing Agentic AI in Regulated UK Enterprises"* |

---

## Target Multi-Cloud & Hybrid Reference Architecture
![Sovereign Multi-Cloud Target Architecture](./01-sovereign-multicloud-target-architecture.png)

### Architectural Highlights
* **UK Data Sovereignty (`eu-west-2` London):** All production financial, healthcare, and AI inference workloads reside strictly within London availability zones under KMS customer-managed keys.
* **Cross-Cloud Identity Federation:** Federates corporate **Microsoft Entra ID (Azure)** with **AWS IAM Identity Center** via SAML 2.0 / OIDC—eliminating duplicate identity stores while maintaining Zero Trust least-privilege access.
* **Preventative & Detective Governance:** Enforced via AWS Organizations Organizational Units (`Platform`, `Security`, `Workloads`), Service Control Policies (SCPs), and centralised AWS Security Hub CSPM monitoring across AWS, Azure, and GCP benchmarks.

---

## Live AWS Governance & Multi-Account Implementation Evidence

### 1. Multi-Account Organizational Structure (`Root` -> `Platform` / `Security` / `Workloads`)
![AWS Organizations Landing Zone](./02-aws-organizations-landing-zone.png)

### 2. Preventative Service Control Policies (SCP Guardrails)
![AWS Service Control Policies](./02b-aws-scp-guardrails.png)

### 3. Centralised Multi-Cloud Security Posture (AWS Security Hub — London `eu-west-2`)
![AWS Security Hub Multi-Cloud Posture](./03-aws-security-hub-governance.jpg)

---

## Repository Structure
```text
enterprise-cloud-transformation-portfolio/
├── README.md                                                     # Executive Overview & Live Evidence
├── 01-strategy-rfp/
│   ├── workload-placement-matrix.md                              # 7Rs & AWS vs. Azure vs. GCP Decision Matrix
│   └── executive-pitch-deck.md                                   # 10-Slide Board Presentation & Speaker Notes
├── 02-sovereign-multicloud-landing-zone/
│   ├── adrs/ADR-001-aws-control-tower-and-entra-id-federation.md # Cross-Cloud Architecture Decision Record
│   └── terraform/main.tf                                         # Modular AWS Organizations, SCPs & SSO IaC
├── 03-enterprise-agentic-ai/
│   └── bedrock-agentic-governance-blueprint.md                   # Secure RAG, Agentic Guardrails & STRIDE Matrix
└── 04-campaign-whitepaper/
    └── sovereign-sustainable-agentic-ai-whitepaper.md            # Executive Thought Leadership Campaign Asset
```
