# 15 — SECURITY, RELIABILITY & COST (WELL-ARCHITECTED, DR, FINOPS)

> **Teaching contract (for ANY Claude session given this file):**
> This file lists WHAT to learn, not the explanations. Teach one leaf at a time, in file order, Basic → Intermediate → Advanced.
> For each leaf: plain-English concept + why it exists + analogy → exact verified CLI/policy/IaC → line-by-line breakdown → tie-back → key takeaway → ⚠ NOTE → AWS ↔ Azure comparison table.
> Comma-separated items on one line are separate leaf topics. Verify service names, SLAs, pricing models, and framework pillars against current docs; never invent numbers. Gap-check and add missing topics. Summary table + confirmation after each section.
> Levels: (B) (I) (A). Cloud tags: [AWS] [AZ] [BOTH]. Core tags: [SEC] [PERF] [DBMS] [DS/ALGO] [CN] [SE].
> Three parts: Part A Security, Part B Reliability/Resilience/Performance, Part C Cost & Operational Excellence. Each ends with troubleshooting.

---

## 1. MINDMAP

```
SECURITY, RELIABILITY & COST
│
├── PART A — SECURITY
│   ├── A1. Security foundations (B → I) [SEC]
│   │   ├── CIA triad, defense in depth, least privilege, zero trust, attack surface, threat actors, kill chain/MITRE ATT&CK for cloud (overview)
│   │   ├── Threat modeling (STRIDE, data-flow diagrams), risk assessment, security vs usability
│   │   ├── Shared responsibility by service model (IaaS/PaaS/SaaS) — AWS and Azure matrices
│   │   ├── Cryptography basics: symmetric vs asymmetric, hashing, HMAC, digital signatures, key exchange (Diffie-Hellman), PKI & certificates, envelope encryption, key rotation, FIPS/HSM concepts
│   │   └── Compliance & frameworks: ISO 27001, SOC 2, PCI DSS, HIPAA, GDPR, India's DPDP Act (overview), CIS Benchmarks, NIST CSF; audit evidence & reports (AWS Artifact, Microsoft Service Trust Portal)
│   ├── A2. Data protection (I → A) [SEC]
│   │   ├── AWS KMS: keys (AWS-owned/AWS-managed/customer-managed), key policies, grants, aliases, rotation, multi-region keys, envelope encryption & data keys, encryption context, CloudHSM, ACM/ACM-PCA, Secrets Manager (rotation, replication), SSM Parameter Store (String/SecureString)
│   │   ├── Azure Key Vault: vaults vs Managed HSM, keys/secrets/certificates, access (RBAC vs access policies), soft delete & purge protection, rotation policies, private endpoints, customer-managed keys for storage/disks/SQL, managed identity usage
│   │   ├── Encryption at rest & in transit per service; TLS enforcement; mTLS; certificate lifecycle & expiry monitoring
│   │   ├── Data discovery/classification: Macie, Purview (overview), DLP, tokenization/masking basics
│   │   └── Backups & ransomware resilience: immutable backups (Vault Lock, Object Lock, Azure immutability), air-gapped copies, restore testing
│   ├── A3. Detection & response (I → A) [SEC]
│   │   ├── AWS: GuardDuty, Security Hub, Inspector, Detective, Macie, Config, IAM Access Analyzer, CloudTrail Lake, Audit Manager, Security Lake (overview), Firewall Manager, WAF/Shield
│   │   ├── Azure: Defender for Cloud (CSPM/CWP, secure score, regulatory compliance), Microsoft Sentinel (SIEM/SOAR overview), Entra ID Protection, Defender for Servers/Storage/SQL/Containers/Key Vault, Azure Policy, Azure Firewall/WAF/DDoS
│   │   ├── Logging for security: org-wide trails, centralized log archive account/workspace, retention, tamper protection, alerting on root/Global Admin use, console logins without MFA, security-group changes, key creation, disabled logging
│   │   ├── Vulnerability & patch management: image scanning, OS patching, dependency scanning, CVE triage (CVSS/EPSS/KEV), SBOM
│   │   └── Security incident response playbooks: compromised access key, compromised instance/VM, exposed S3/Blob, crypto-mining, phishing/credential theft, ransomware, insider misuse; containment → eradication → recovery; evidence handling
│   ├── A4. Application & infrastructure security (I → A) [SEC]
│   │   ├── OWASP Top 10 (web, API), SSRF & IMDS abuse (IMDSv2, Azure IMDS protections), injection, broken auth, misconfiguration, supply-chain attacks
│   │   ├── Secure network design recap: private-by-default, egress control, WAF, DDoS, bastion alternatives
│   │   ├── Secure CI/CD & IaC: scanning, signed artifacts, least-privilege pipelines, secrets handling
│   │   ├── Container/Kubernetes security recap (modules 05 & 13)
│   │   └── Hardening baselines: CIS benchmarks, AWS Foundational Security Best Practices, Microsoft Cloud Security Benchmark
│   └── A5. Security learning labs (free) 
│       ├── flaws.cloud / flaws2.cloud (AWS), CloudGoat (needs account), OWASP Juice Shop, DVWA, TryHackMe/HackTheBox cloud rooms (free tiers) [verify availability], Microsoft Learn security modules, AWS Skill Builder security courses
│       └── Ethics & legality: only test systems you own/are authorized to test; provider pentest policies
│
├── PART B — RELIABILITY, RESILIENCE & PERFORMANCE
│   ├── B1. Well-Architected frameworks (B → I)
│   │   ├── AWS Well-Architected Framework: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability; lenses (Serverless, SaaS, Data Analytics, ML…); Well-Architected Tool; Well-Architected Labs
│   │   ├── Azure Well-Architected Framework: Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency; workload assessments; Azure Architecture Center; Cloud Adoption Framework; Azure Advisor
│   │   └── Using frameworks in design reviews; trade-off analysis; architecture decision records
│   ├── B2. Reliability engineering (I → A) [SE] [PERF]
│   │   ├── Failure modes & effects, fault domains (instance, rack, AZ, region, account/subscription, provider), blast radius, cell-based architecture, bulkheads, shuffle sharding (concept)
│   │   ├── Availability math: serial vs parallel, composite SLA calculations, SLO vs SLA, downtime budgets; provider SLAs (EC2/VM, S3/Blob, RDS/Azure SQL…) — read and compute
│   │   ├── Resiliency patterns: timeouts, retries with exponential backoff + jitter, circuit breakers, bulkheads, rate limiting, load shedding, backpressure, graceful degradation, idempotency, health endpoint monitoring, static stability, fail-fast
│   │   ├── Stateless design & externalized state; session/state replication; data replication & consistency under failure [DBMS]
│   │   ├── Load balancing & health checks design; autoscaling for resilience; capacity headroom; quota management; N+1 / N+2 capacity
│   │   ├── Dependencies: soft vs hard dependencies, dependency graph, third-party risk, regional service dependencies, control-plane vs data-plane dependence during recovery
│   │   └── Testing reliability: load/stress/soak tests (k6, Locust, JMeter), failover tests, chaos experiments, game days, DR drills
│   ├── B3. Backup, DR & business continuity (I → A)
│   │   ├── RPO/RTO definitions & business impact analysis; tiering of applications
│   │   ├── DR strategies: backup & restore, pilot light, warm standby, multi-site active/active; cost vs recovery trade-offs
│   │   ├── Backup strategy: 3-2-1(-1-0) rule, retention policies, application-consistent backups, database PITR, cross-region/cross-account copies, restore testing & automation
│   │   ├── AWS: AWS Backup, Elastic Disaster Recovery (DRS), cross-region replication (S3/RDS/Aurora Global/DynamoDB global tables), Route 53 failover/ARC (Application Recovery Controller) [verify], multi-region IaC
│   │   ├── Azure: Azure Backup, Azure Site Recovery, paired regions/geo-replication, Traffic Manager/Front Door failover, zone-redundant services, Business Continuity Center
│   │   ├── DR runbooks: failover & failback, DNS/TTL considerations, data consistency checks, secrets/keys availability in DR region, quota pre-provisioning, communication plan
│   │   └── Region/zone outage playbooks; provider-wide control-plane impairment strategy
│   ├── B4. Performance efficiency (I → A) [PERF]
│   │   ├── Right-sizing & instance/SKU selection, autoscaling tuning, caching layers (CDN, app cache, DB cache), async offloading, database tuning/indexing, connection pooling, compression, HTTP/2–3, efficient serialization
│   │   ├── Performance testing methodology: baselines, workload models, percentile targets, bottleneck hunting (USE method), profiling
│   │   ├── Network performance: placement, accelerated networking, data locality, cross-AZ chatter
│   │   └── Capacity planning & forecasting
│   └── B5. Reliability troubleshooting (I → A)
│       ├── Failover didn't work (health checks, DNS TTL, stale connections, missing quota, config drift in DR region, IAM/KMS key unavailable)
│       ├── Autoscaling too slow/too aggressive; capacity exhaustion; cascading failures after partial outage; retry storms; thundering herd on recovery
│       ├── Backup restore fails/untested; RPO miss due to replication lag
│       └── SLA misunderstanding (what's covered, credits vs prevention), dependency surprises
│
└── PART C — COST OPTIMIZATION (FINOPS) & OPERATIONAL EXCELLENCE
    ├── C1. FinOps foundations (B → I)
    │   ├── Cloud pricing models: on-demand, savings plans/reserved capacity, spot, free tiers, tiered pricing, per-request, data transfer, support plans
    │   ├── FinOps lifecycle: inform → optimize → operate; unit economics (cost per user/request); showback/chargeback; budgets & forecasts
    │   ├── Cost allocation: tagging strategy, accounts/subscriptions/resource groups as boundaries, cost categories, split cost allocation for containers
    │   └── AWS tools: Billing & Cost Management, Cost Explorer, Budgets (+ actions), Cost Anomaly Detection, CUR/Data Exports + Athena, Compute Optimizer, Trusted Advisor, Pricing Calculator, Savings Plans/RI recommendations; Azure tools: Cost Management + Billing (analysis, budgets, alerts, anomaly alerts, exports), Advisor cost recommendations, Pricing Calculator, Reservations/Savings Plans, Azure Hybrid Benefit
    ├── C2. Optimization techniques (I → A)
    │   ├── Right-sizing & scheduling (stop dev/test off-hours), autoscaling, Graviton/ARM & newer generations, spot for fault-tolerant workloads
    │   ├── Storage: lifecycle/tiering, delete snapshots/unattached disks, compression/dedup, log retention tuning
    │   ├── Network: NAT gateway/egress minimization (VPC endpoints), cross-AZ traffic, CDN offload, data transfer architecture
    │   ├── Database & serverless: capacity modes, reserved capacity, memory tuning for Lambda, API request costs
    │   ├── Observability costs: log volume control, metric cardinality, sampling
    │   ├── Commitment strategy: coverage vs utilization, term/payment choices, risk management
    │   └── Architecture-level optimizations: managed vs self-managed trade-offs, multi-region cost, build-vs-buy
    ├── C3. Operational excellence (I → A)
    │   ├── Everything as code, small reversible changes, runbooks, automation, learning from failure, ops metrics, game days
    │   ├── Release/change processes, environments, tagging/naming standards, resource lifecycle & decommissioning
    │   └── Governance at scale: guardrails, policy-as-code, landing zones, account vending, documentation & ADRs
    ├── C4. Sustainability (B)
    │   └── Region carbon intensity, right-sizing, efficient architectures; AWS Customer Carbon Footprint Tool / Microsoft Emissions Impact Dashboard
    └── C5. Cost troubleshooting (B → I)
        ├── "Why did my bill spike?": Cost Explorer/Cost Analysis by service/usage type/tag/region; check NAT/data transfer, idle LBs/IPs, snapshots, log ingestion, runaway Lambda/Functions, unattached disks, forgotten clusters (EKS/AKS), GPU instances, spot/on-demand mix, cross-region replication
        ├── Free-tier traps; credit expiry; marketplace charges; support plan costs
        ├── Response playbook: stop the bleed, tag, delete, set budget actions, document, add guardrails
        └── Anomaly detection setup and alert routing
```

## 2. LEVELED TABLE

| Level | Topics |
|---|---|
| (B) | CIA/defense in depth/shared responsibility, KMS/Key Vault basics, backups, RPO/RTO, Well-Architected pillars, tagging, budgets & cost explorer |
| (I) | Envelope encryption, GuardDuty/Defender, security logging, DR strategies, composite SLAs, resiliency patterns, load testing, right-sizing, savings plans, anomaly detection |
| (A) | Threat modeling, security IR playbooks, multi-region active-active, cell-based design, chaos/DR drills at scale, FinOps unit economics, commitment optimization |

## 3. AWS ↔ AZURE MAPPING

| Concept | AWS | Azure |
|---|---|---|
| Key management | KMS / CloudHSM | Key Vault / Managed HSM |
| Secrets | Secrets Manager / Parameter Store | Key Vault secrets / App Configuration |
| Certificates | ACM / ACM PCA | Key Vault certs / App Service certs |
| Threat detection | GuardDuty | Defender for Cloud / Sentinel |
| Posture mgmt | Security Hub / Config | Defender for Cloud (CSPM) / Policy |
| Vulnerability scanning | Inspector | Defender for Cloud (vulnerability assessment) |
| SIEM | Security Lake + partner / OpenSearch | Microsoft Sentinel |
| Framework | Well-Architected (6 pillars) | Well-Architected (5 pillars) |
| Backup | AWS Backup | Azure Backup |
| DR orchestration | Elastic Disaster Recovery | Azure Site Recovery |
| Failover traffic | Route 53 failover / ARC / Global Accelerator | Traffic Manager / Front Door |
| Chaos | Fault Injection Service | Chaos Studio |
| Cost tools | Cost Explorer / Budgets / CUR | Cost Management / Budgets / Exports |
| Commitments | Savings Plans / RIs | Savings plans / Reservations |
| Right-sizing | Compute Optimizer | Azure Advisor |

## 4. LABS (FREE-TIER-SAFE)

- [ ] L15.1 Threat-model a 3-tier app (STRIDE); produce a DFD in Mermaid and a mitigations table
- [ ] L15.2 KMS envelope encryption demo with the CLI/SDK; cross-account key policy exercise; Key Vault + managed identity secret read (sandbox/student)
- [ ] L15.3 Enable GuardDuty/Config/Security Hub (watch cost; short-lived) and review findings; simulate a finding safely
- [ ] L15.4 Complete flaws.cloud levels; write what misconfigs enabled each [verify availability]
- [ ] L15.5 Write a "leaked access key" runbook and run a tabletop exercise
- [ ] L15.6 Compute composite SLA for your architecture; propose changes to reach a target
- [ ] L15.7 Implement backup + restore drill (S3 versioning, EBS snapshot restore, RDS PITR); measure RPO/RTO
- [ ] L15.8 Pilot-light DR in a second region using IaC (short-lived); failover with Route 53; failback
- [ ] L15.9 Load test with k6/Locust; find the bottleneck; tune; retest
- [ ] L15.10 Cost review: budgets, anomaly detection, orphan-resource sweep script, Pricing Calculator estimate for your capstone on both clouds

## 5. TROUBLESHOOTING DRILLS

- [ ] Public bucket/blob discovered — contain and audit exposure
- [ ] Credentials found in public GitHub repo — rotate, review CloudTrail/Activity Log, scope damage
- [ ] Failover test fails because KMS key/secret not available in DR region
- [ ] Retry storm after a dependency outage — implement backoff, jitter, circuit breaker
- [ ] Bill spike investigation using only cost tools and tags
- [ ] Certificate expiry outage and prevention (monitoring + auto-renew)

## 6. CAPSTONE / DONE WHEN

- [ ] Produce a Well-Architected review (both frameworks) of your capstone app with prioritized remediation items
- [ ] Run a full DR drill with measured RPO/RTO and a written postmortem
- [ ] Present a security + cost baseline: guardrails, detection, budgets, runbooks
- [ ] Explain shared responsibility, envelope encryption, composite SLAs, and the five DR strategies to an interviewer

## 7. OFFICIAL SOURCES

AWS Well-Architected Framework & Labs · AWS Security Best Practices / Security Reference Architecture / Incident Response guide · AWS KMS & Key Vault docs · Microsoft Cloud Security Benchmark · Defender for Cloud docs · Azure Well-Architected Framework · Azure Architecture Center (reliability, DR) · AWS "Disaster Recovery of Workloads on AWS" whitepaper · Azure Backup/ASR docs · FinOps Foundation (framework & free resources) · AWS Cost Management & Azure Cost Management docs · OWASP Top 10 · MITRE ATT&CK Cloud Matrix · CIS Benchmarks
