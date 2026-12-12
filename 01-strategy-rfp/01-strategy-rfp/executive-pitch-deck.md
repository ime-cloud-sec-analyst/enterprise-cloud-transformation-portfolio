# Flagship 1: Board-Level Executive Pitch Deck & Speaker Notes
**Engagement:** Meridian Sovereign Financial Group — Cloud & Agentic AI Transformation  
**Audience:** Chief Executive Officer (CEO), Chief Information Officer (CIO), Chief Information Security Officer (CISO), Chief Financial Officer (CFO)  

---

## Slide 1: Title & Executive Mandate
* **Title:** Sovereign, Sustainable, and AI-Ready: Meridian Cloud Transformation Roadmap
* **Subtitle:** Exiting Legacy Data Centres Safely While Unlocking Governed Agentic AI
* **Speaker Note:** *"Good morning. Today we present a commercially grounded, regulator-ready roadmap to exit our two ageing data centres within 15 months, reduce 3-year IT run costs by 28%, and establish a UK-sovereign foundation for enterprise AI."*

## Slide 2: The Case for Change (Current-State Pain Points)
* **Hardware & Lease Cliff:** £9.5M mandatory hardware refresh due within 18 months.
* **Regulatory Exposure:** Single-site failover risks under PRA SS2/21 operational resilience rules.
* **Innovation Bottleneck:** 14-week infrastructure provisioning cycles prevent AI and digital product launches.
* **ESG Pressure:** Legacy data centres operate at 1.85 PUE, jeopardising 2027 net-zero commitments.

## Slide 3: Target Multi-Cloud & Hybrid Architecture
* **Visual Asset:** Embed `./01-sovereign-multicloud-target-architecture.png`
* **Key Message:** AWS (`eu-west-2` London) serves as our sovereign production & AI hub, seamlessly federated with existing Microsoft Entra ID (Azure) corporate identity.
* **Speaker Note:** *"Rather than ripping and replacing corporate identity, we federate Microsoft Entra ID directly into AWS IAM Identity Center—giving staff seamless single sign-on while keeping regulated workloads inside London."*

## Slide 4: Why AWS-First? Workload Placement Trade-Offs
* **Data Sovereignty:** 100% UK data residency (`eu-west-2`) with Customer-Managed KMS Keys.
* **AI Velocity:** Amazon Bedrock enables multi-model GenAI with native Guardrails and zero model training on client data.
* **FinOps & Carbon Advantage:** AWS Graviton processors deliver 40% better price-performance and 60% lower energy footprint.

## Slide 5: 7Rs Migration Strategy & 15-Month Wave Plan
* **Wave 1 (Months 1–3):** Retire/SaaS (38 apps) -> £1.1M immediate annual savings.
* **Wave 2 (Months 3–6):** Rehost via AWS MGN (45 apps) -> De-risk data centre lease deadline.
* **Wave 3 (Months 6–11):** Replatform to RDS & EKS (52 apps) -> Cut legacy database licensing by 45%.
* **Wave 4 (Months 9–15):** Refactor & Agentic AI (30 apps) -> Launch AI-powered customer & risk workflows.

## Slide 6: Sovereign Landing Zone & Preventative Guardrails
* **Visual Assets:** Embed `./02-aws-organizations-landing-zone.png` & `./02b-aws-scp-guardrails.png`
* **Key Message:** Multi-account isolation (`Platform`, `Security`, `Workloads`) governed by automated Service Control Policies (SCPs) that block non-UK regions and privilege escalation before deployment.

## Slide 7: Continuous Multi-Cloud Security & Compliance Assurance
* **Visual Asset:** Embed `./03-aws-security-hub-governance.png`
* **Key Message:** Single-pane-of-glass security posture across AWS, Azure, and GCP benchmarks mapped to ISO 27001, NIST CSF, and PRA SS2/21.

## Slide 8: Enterprise Agentic AI — Innovation Without Uncontrolled Risk
* **Architecture:** Amazon Bedrock RAG + Agentic workflows connected to core banking APIs.
* **Zero Trust AI Guardrails:** Automated PII redaction, prompt-injection filtering, strict IAM tool permissions, and mandatory human-in-the-loop approval for high-value actions.

## Slide 9: 3-Year Financial Business Case & ESG Impact
* **Net 3-Year Savings:** £6.8M (28.4% TCO reduction) after accounting for £1.6M AWS MAP funding credits.
* **Payback Period:** 14 months.
* **Carbon Reduction:** 44% drop in IT Scope 2/3 emissions through Graviton adoption and elastic auto-scaling.

## Slide 10: Recommended Next Steps (30-Day Mobilize Kickoff)
1. **Approve Target Architecture & ADR-001** at Thursday's Architecture Review Board.
2. **Initiate 4-Week Mobilize Sprint:** Provision London Landing Zone via Terraform and run automated dependency discovery on Wave 1–2 workloads.
3. **Establish FinOps & ESG Cloud Centre of Excellence (CCoE)** with joint Engineering, Risk, and Finance ownership.
