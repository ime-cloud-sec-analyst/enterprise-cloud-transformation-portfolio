# Flagship 1: Enterprise Cloud Strategy, 7Rs Disposition & Multi-Cloud Workload Placement Matrix

**Client Profile:** Meridian Sovereign Financial Group (UK Tier-2 Retail Bank & Regulated Health-Wealth Provider)  
**Engagement Scope:** Legacy On-Premises Data Centre Exit (180 Applications) -> Sovereign Multi-Cloud Target Operating Model  
**Lead Architect:** Managing Consultant – Cloud & AI Transformation  

---

## 1. Executive Context & Strategic Drivers
Meridian Sovereign Financial Group operates two ageing UK colocation data centres facing hardware end-of-life within 18 months, rising energy/carbon overhead, and rigid release cycles that block generative AI adoption.

### Core Business & Regulatory Mandates
* **UK Data Sovereignty & Operational Resilience:** Strict adherence to PRA SS2/21 (Outsourcing and Third Party Risk Management), FCA operational resilience guidelines, UK GDPR, and NHS DSPT (for health-wealth records), requiring primary residency in **London (`eu-west-2`)**.
* **FinOps & ESG Carbon Reduction:** Target a **28% 3-year TCO reduction** and **42% Scope 2/3 compute carbon intensity reduction** aligned with UK net-zero reporting.
* **AI-Ready Foundation:** Establish governed, low-latency access between core customer data lakes and enterprise generative/agentic AI workloads.

---

## 2. Hyperscaler Evaluation & Workload Placement Decision Matrix
Rather than forcing a single-cloud dogma or an overly complex active-active multi-cloud runtime, workloads are placed using a **fit-for-purpose decision engine**:

| Evaluation Dimension | AWS (`eu-west-2` London) — **Primary Platform** | Microsoft Azure (`UK South`) — **Identity & Productivity** | Google Cloud (`europe-west2`) — **Evaluated Alternative** |
| :--- | :--- | :--- | :--- |
| **UK Sovereignty & Compliance** | **Winner:** Full 3-AZ London region with Nitro enclaves, KMS CMKs, and mature PRA/FCA financial blueprints. | Strong UK South footprint; already deployed for corporate M365 & Entra ID. | Strong analytics/AI, but smaller UK financial services ecosystem footprint for client's core banking stack. |
| **Engineering & Delivery Velocity** | **Winner:** Deepest internal team fluency, mature Control Tower + Terraform modules, and fastest time-to-value. | Moderate; requires additional platform engineering upskilling for core transactional workloads. | Low internal readiness; would introduce third-provider operational overhead and skill fragmentation. |
| **Enterprise GenAI & Agentic AI** | **Winner:** Amazon Bedrock provides multi-model choice (Claude, Titan, Llama) with native Guardrails and zero data retention in `eu-west-2`. | Strong via Azure OpenAI Service; retained as secondary option for M365 Copilot workflows. | Strong Vertex AI capabilities, but cross-cloud data egress latency to core AWS data lake penalizes RAG performance. |
| **FinOps & Sustainability** | **Winner:** AWS Graviton4 instances deliver up to 40% better price-performance and up to 60% lower energy consumption. | Competitive Reserved Instance pricing for Windows/SQL Server workloads. | Strong carbon-free energy matching, offset by multi-cloud egress and governance duplication costs. |

**Strategic Verdict:** Adopt an **AWS-First Target Architecture** (`eu-west-2` London) for all core banking, data lakehouse, and Agentic AI workloads, while leveraging **Microsoft Entra ID (Azure)** as the authoritative corporate identity provider via SAML 2.0/OIDC federation.

---

## 3. Portfolio Disposition (7Rs Migration Wave Plan)

| 7Rs Strategy | App Count | Target Architecture Pattern | Migration Wave | Business & Risk Justification |
| :--- | :---: | :--- | :---: | :--- |
| **Retire / Repurchase** | 38 | Decommission legacy tools; migrate HR/CRM to SaaS | **Wave 1 (Months 1–3)** | Immediate FinOps quick win (~£1.1M/yr saved) and reduced attack surface before migration starts. |
| **Rehost (Lift & Shift)** | 45 | AWS Application Migration Service (MGN) -> EC2 (Graviton) | **Wave 2 (Months 3–6)** | Rapid data centre exit for commercial off-the-shelf (COTS) apps with hard lease deadlines. |
| **Replatform** | 52 | Amazon RDS Multi-AZ (PostgreSQL) & AWS Fargate / EKS | **Wave 3 (Months 6–11)** | Eliminates proprietary database licensing costs and automates OS patching/scaling. |
| **Refactor (Cloud-Native)** | 30 | Event-driven microservices (EKS, Lambda, DynamoDB, Bedrock) | **Wave 4 (Months 9–15)** | Unlocks real-time digital banking APIs and governed Agentic AI customer servicing. |
| **Retain** | 15 | Mainframe core ledger (connected via AWS Direct Connect) | **Ongoing** | High-risk core ledger isolated behind private Direct Connect (`<5ms` latency) until Phase 2 modernisation. |

---

## 4. 3-Year Financial Business Case & ESG Impact Summary
* **Total Migration Investment (Mobilize + Migrate):** £4.2M (partially offset by £1.6M AWS Migration Acceleration Program [MAP] funding credits).
* **Net 3-Year TCO Savings:** **£6.8M (28.4% reduction)** vs. on-premises hardware refresh and colocation renewal.
* **Payback Period:** **14 months** post-Wave 2 cutover.
* **Sustainability Outcome:** **44% reduction in annual IT carbon emissions (tCO2e)** via Graviton compute right-sizing and decommissioning underutilized legacy servers (35% average utilisation -> 78% cloud utilisation).
