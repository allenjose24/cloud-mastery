# 00 — MASTER ROADMAP & PHASE 0 SETUP (AWS + Azure Cloud Engineer, Troubleshooting-First)

> **Teaching contract (for ANY Claude session given this file):**
> This file lists WHAT to learn, not the explanations. Teach one leaf at a time, in file order, Basic → Intermediate → Advanced.
> For each leaf: plain-English concept + why it exists + real-world analogy → exact verified command/config → line-by-line / flag-by-flag breakdown → tie-back to earlier modules → key takeaway (interview-ready) → ⚠ NOTE on common misconceptions → AWS ↔ Azure comparison table where relevant.
> Comma-separated items on one line are separate leaf topics. Verify anything version-sensitive against official docs (docs.aws.amazon.com, learn.microsoft.com/azure) or web search before teaching; never invent flags. Gap-check this list against current docs and add missing important topics. After each section give a summary table and ask to proceed.
> Levels: **(B)** Basic · **(I)** Intermediate · **(A)** Advanced. Cloud tags: **[AWS] [AZ] [BOTH]**.
> Core-subject tags (only where the link is real): **[OS] [CN] [DBMS] [DS/ALGO] [SE] [DM] [SEC] [PERF]**.
> Learner goals: (1) understand how cloud works under the hood, from user to server to backend; (2) become excellent at troubleshooting production incidents; (3) free-only hands-on (no credit card where possible); (4) document everything in a GitHub repo.

---

## 1. MASTER MINDMAP (ALL MODULES)

```
CLOUD ENGINEER (AWS + AZURE) — TROUBLESHOOTING-FIRST
│
├── PHASE 0 — SETUP & SAFETY ........................ 00_Master_Roadmap_and_Setup.md (this file)
│
├── PHASE 1 — HOW THE CLOUD REALLY WORKS
│   └── 01_Cloud_Internals_and_Request_Flow.md
│
├── PHASE 2 — FOUNDATIONS (cloud-agnostic, troubleshooting DNA)
│   ├── 02_Linux_and_Operating_Systems.md
│   ├── 03_Networking_Fundamentals.md
│   ├── 04_Scripting_Git_and_Data_Formats.md
│   └── 05_Containers_and_Docker.md
│
├── PHASE 3 — CORE CLOUD SERVICES (AWS ↔ Azure side by side)
│   ├── 06_Identity_and_Governance.md
│   ├── 07_Compute.md
│   ├── 08_Storage.md
│   ├── 09_Cloud_Networking.md
│   ├── 10_Databases.md
│   └── 11_Serverless_and_Messaging.md
│
├── PHASE 4 — AUTOMATION & PLATFORMS
│   ├── 12_IaC_and_CICD.md
│   └── 13_Kubernetes_and_Cloud_Containers.md
│
├── PHASE 5 — OPERATIONS & RESILIENCE
│   ├── 14_Observability_and_Incident_Response.md
│   └── 15_Security_Reliability_and_Cost.md
│
├── PHASE 6 — MASTERY
│   ├── 16_Troubleshooting_Lab.md
│   └── 17_Certifications_and_Portfolio.md
```

## 2. SUGGESTED ORDER, PACE & DEPENDENCIES

| Order | Module | Approx. time (10–12 h/week) | Depends on | Main cloud |
|---|---|---|---|---|
| 0 | 00 Setup | Week 1 | — | Both |
| 1 | 01 Internals & Request Flow (first pass: overview) | Weeks 1–2 | — | Both |
| 2 | 02 Linux & OS | Weeks 2–6 | 00 | Neutral |
| 3 | 03 Networking | Weeks 3–8 | 02 (parallel) | Neutral |
| 4 | 04 Scripting/Git/Data | Weeks 4–7 | 02 | Neutral |
| 5 | 05 Containers/Docker | Weeks 7–9 | 02, 03 | Neutral |
| 6 | 06 Identity & Governance | Weeks 9–11 | 03 | AWS first, map to AZ |
| 7 | 07 Compute | Weeks 10–12 | 06 | AWS first, map to AZ |
| 8 | 08 Storage | Weeks 12–13 | 07 | AWS first, map to AZ |
| 9 | 09 Cloud Networking | Weeks 13–16 | 03, 07 | AWS first, map to AZ |
| 10 | 10 Databases | Weeks 16–18 | 08, 09 | AWS first, map to AZ |
| 11 | 11 Serverless & Messaging | Weeks 18–20 | 06, 09 | AWS first, map to AZ |
| 12 | 12 IaC & CI/CD | Weeks 20–26 | all of Phase 3 | Both |
| 13 | 13 Kubernetes & Cloud Containers | Weeks 24–30 | 05, 09, 12 | Both |
| 14 | 14 Observability & Incident Response | Weeks 28–34 | 07–11 | Both |
| 15 | 15 Security, Reliability, Cost | Weeks 32–38 | 06–14 | Both |
| 16 | 16 Troubleshooting Lab (runs throughout, formal block at end) | Ongoing + Weeks 36–44 | all | Both |
| 17 | 17 Certifications & Portfolio | Weeks 36–48 | all | Both |

> Re-visit module 01 at the end of Phase 3 for the second pass (deep flow with real traces).
> Start Azure certification track (AZ-900 → AZ-104) around month 4–5 once AWS fundamentals are stable.

---

## 3. PHASE 0 — SETUP & SAFETY (TOPIC MAP)

```
PHASE 0 — SETUP & SAFETY
│
├── 0.1 Accounts & Access (B)
│   ├── AWS sign-up: new builder flow, Free plan vs Paid plan, credits [AWS]
│   │   ├── Eligibility rules (new customers only), credit expiry window, what happens at end of free plan
│   │   ├── Verification step (payment method may still be requested), regional/billing profile
│   │   └── Services excluded from free plan, always-free services
│   ├── Azure access paths [AZ]
│   │   ├── Azure for Students (no card; full-time students) — eligibility & renewal
│   │   ├── Azure free account (card for identity verification), pay-as-you-go
│   │   ├── Microsoft Learn sandboxes (no subscription needed)
│   │   └── Microsoft Entra tenant basics (tenant vs subscription)
│   ├── GitHub account, GitHub Education/Student Developer Pack (if eligible), GitHub Codespaces free quota
│   ├── Free learning portals: AWS Skill Builder, AWS Builder Center, Microsoft Learn, Microsoft Reactor/Learn events
│   └── Email strategy: dedicated email for cloud accounts, password manager, recovery codes
│
├── 0.2 Account Hardening — Day-One Checklist (B)
│   ├── Root account: strong password, hardware/authenticator MFA, no access keys, never used for daily work [AWS] [SEC]
│   ├── Daily-use identity: IAM Identity Center user (preferred) or IAM user with MFA [AWS]
│   ├── Azure: MFA on account, avoid using Global Admin day-to-day, Owner vs Contributor [AZ]
│   ├── Budgets & billing alerts: AWS Budgets, billing alarms, Cost Explorer; Azure Cost Management budgets/alerts [BOTH]
│   ├── Spend guardrails: region restriction, service allow-list mindset, quotas awareness
│   ├── Tagging convention for every lab resource (owner, lab, expiry-date)
│   ├── CLI credentials hygiene: SSO login / short-lived creds, never commit keys, ~/.aws, ~/.azure permissions [SEC]
│   └── Teardown habit: end-of-session cleanup checklist, orphan finder (unattached volumes, EIPs, NAT gateways, load balancers, public IPs)
│
├── 0.2b Cost Traps to Memorize (B)
│   ├── NAT Gateway hourly + data charges, idle load balancers, unattached EBS / managed disks, public IPv4 charges
│   ├── EKS/AKS control plane fees, Azure Firewall / Bastion / VPN Gateway hourly charges, Premium SSD, Log Analytics ingestion
│   ├── Data transfer (internet egress, cross-AZ, cross-region), snapshots, CloudWatch Logs retention
│   └── "Forgot to delete" patterns & detection
│
├── 0.3 Local Workstation (B)
│   ├── Windows: enable WSL2, install Ubuntu LTS, systemd in WSL, file-system performance (work inside ~/ not /mnt/c) [OS]
│   ├── Terminal: Windows Terminal, bash/zsh, tmux, dotfiles repo
│   ├── Editor: VS Code + Remote-WSL, extensions (AWS Toolkit, Azure Tools, Terraform, Docker, Kubernetes, YAML, Markdown, GitLens)
│   ├── Core tools: git, curl, wget, jq, yq, unzip, make, python3 + venv + pip, node (optional)
│   ├── Cloud CLIs: AWS CLI v2, Azure CLI (az), PowerShell + Az module (optional), SSM Session Manager plugin
│   ├── Infra tools: Terraform or OpenTofu, tflint, kubectl, kind, helm, k9s, Docker Engine/Desktop (check licensing)
│   ├── Network & debug tools: dig, mtr, traceroute, tcpdump, nmap, netcat, openssl, iperf3, Wireshark (Windows)
│   └── Verification script: print versions of every tool, check cloud identity (aws sts get-caller-identity, az account show)
│
├── 0.4 Repo & Documentation System (B)
│   ├── Repo layout: /notes (module .md files), /labs (per-lab folder), /iac, /scripts, /diagrams, /postmortems, /cheatsheets
│   ├── Per-lab README template: goal, architecture diagram, steps, commands, cost, teardown, what broke, lessons
│   ├── Commit message convention, branch-per-module, tags per completed phase
│   ├── Diagram tooling: Mermaid in markdown, draw.io/diagrams.net, AWS/Azure architecture icon sets
│   ├── Secret scanning: .gitignore, pre-commit hooks, gitleaks/trufflehog, GitHub secret scanning [SEC]
│   └── Progress tracker: module checklist, weekly log, "bug journal" of every error and its fix
│
├── 0.5 Study System (B)
│   ├── Weekly rhythm: theory block, lab block, break-it block, documentation block, review block
│   ├── Spaced repetition: flashcards (Anki) for commands, ports, status codes, limits
│   ├── Learn-by-teaching: explain-to-rubber-duck, blog notes
│   ├── Time-boxing, daily streak, monthly retrospective
│   └── How to use Claude sessions: pass the module .md file, request "teach next section", request doubt capture, request quizzes & mock incidents
│
└── 0.6 Free Lab Environments Map (B)
    ├── Local: WSL2, Docker, kind/minikube/k3d, Azurite, LocalStack [verify free-use terms], Multipass/VirtualBox/Vagrant
    ├── Browser sandboxes: Microsoft Learn sandboxes, Killercoda, Play with Docker, SadServers [verify availability]
    ├── Cloud free tiers: AWS Free plan credits, Azure for Students / always-free services
    ├── Guided labs: AWS Skill Builder (free labs), AWS Workshops, Microsoft Learn exercises, AWS/Azure quickstarts
    └── Safety rule: anything that can bill → budget alert first, tag, and set teardown reminder
```

## 4. LEVELED TABLE

| Level | Topics |
|---|---|
| (B) | Accounts, MFA, budgets, tags, WSL2, CLIs, repo structure, study system, teardown |
| (I) | SSO/short-lived credentials, orphan detection scripts, pre-commit secret scanning, cost-trap library |
| (A) | Multi-account bootstrap (Organizations + management groups), automated nightly teardown, policy guardrails |

## 5. CHECKLIST — "PHASE 0 DONE WHEN"

- [ ] AWS account created, root MFA on, daily-use identity configured, no root keys
- [ ] Azure access path chosen (Students / free account / Learn sandboxes) and working
- [ ] Budget alerts active on every cloud account that can bill
- [ ] WSL2 Ubuntu working; all CLIs print versions; cloud identity commands succeed
- [ ] GitHub repo created with folder layout, README, .gitignore, secret-scanning hook
- [ ] First lab documented end-to-end with teardown verified (cost = $0)
- [ ] Bug journal started

## 6. LABS

- [ ] L0.1 Create IAM Identity Center user, log in via `aws sso login`, run `aws sts get-caller-identity`
- [ ] L0.2 Create a budget + alert, trigger a test notification
- [ ] L0.3 Launch the smallest free-eligible resource, tag it, delete it, verify no residue
- [ ] L0.4 Run a Microsoft Learn sandbox module and note what the sandbox restricts
- [ ] L0.5 Push repo, add a pre-commit hook that blocks a fake access key

## 7. OFFICIAL SOURCES

AWS Free Tier & Billing docs · AWS CLI User Guide · Microsoft Learn (Azure fundamentals, sandbox docs) · Azure for Students page · WSL documentation (learn.microsoft.com) · Git & GitHub docs
