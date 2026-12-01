# 07 — COMPUTE (EC2 / AZURE VMs / SCALING / PAAS COMPUTE)

> **Teaching contract (for ANY Claude session given this file):**
> This file lists WHAT to learn, not the explanations. Teach one leaf at a time, in file order, Basic → Intermediate → Advanced.
> For each leaf: plain-English concept + why it exists + analogy → exact verified CLI/IaC/console steps → flag-by-flag breakdown → tie-back → key takeaway → ⚠ NOTE → AWS ↔ Azure comparison table.
> Comma-separated items on one line are separate leaf topics. Verify instance families, SKUs, limits, and pricing against current docs; never invent. Gap-check and add missing topics. Summary table + confirmation after each section.
> Levels: (B) (I) (A). Cloud tags: [AWS] [AZ] [BOTH]. Core tags: [OS] [CN] [PERF] [SEC].
> Order: concept → AWS → Azure → side-by-side → failure modes. Serverless is module 11; containers/Kubernetes are module 13.

---

## 1. MINDMAP

```
COMPUTE
│
├── 1. VM FUNDAMENTALS (B)
│   ├── VM anatomy: vCPU (thread vs core), memory, root disk, data disks, NIC(s), image, metadata, identity
│   ├── Instance lifecycle: pending/provisioning → running → stopping/stopped/deallocated → terminated/deleted; what is billed in each state (compute vs disk vs IP)
│   ├── Images: AMIs (public/community/Marketplace/custom, snapshots, sharing, copy across regions) [AWS]; Marketplace/Compute Gallery images, managed images, generalized vs specialized [AZ]
│   ├── Access: key pairs & SSH (Linux), password/RDP (Windows), EC2 Instance Connect, SSM Session Manager [AWS]; SSH/RDP, Azure Bastion, Serial Console, Run Command [AZ]
│   ├── Bootstrapping: user data / custom data, cloud-init, run commands, extensions (VM extensions, Custom Script Extension) 
│   └── Instance metadata service: IMDSv1 vs IMDSv2 (hop limit, tokens) [AWS]; Azure IMDS (+ scheduled events) [AZ] [SEC]
│
├── 2. SIZING & FAMILIES (B → I) [PERF]
│   ├── AWS families: general purpose (M, T), compute-optimized (C), memory-optimized (R, X, z), storage-optimized (I, D, H), accelerated (P, G, Inf, Trn), HPC; naming decoder (m7g.large: family/gen/attributes/size); Graviton (ARM), AMD, Intel
│   ├── Azure series: B (burstable), D (general), E (memory), F (compute), L (storage), N (GPU), H (HPC), M (large memory); naming decoder (Standard_D4s_v5); Cobalt (ARM), AMD, Intel
│   ├── Burstable credit models: T-family unlimited/standard & CPU credits; B-series credit banking; credit exhaustion symptoms
│   ├── Choosing size: CPU vs memory vs network vs EBS bandwidth limits; benchmarking; right-sizing tools (Compute Optimizer, Azure Advisor)
│   ├── Networking performance: ENA, EFA, placement groups; Accelerated Networking (SR-IOV) [CN]
│   ├── Storage attachment limits per instance (IOPS/throughput caps at VM level) 
│   └── ARM vs x86 migration considerations (multi-arch images/binaries)
│
├── 3. PURCHASING & CAPACITY MODELS (I)
│   ├── On-demand, Savings Plans/Reserved Instances/Reservations, Spot (interruption notice, spot fleets) / Azure Spot VMs (eviction policies), dedicated hosts/tenancy, capacity reservations / reserved capacity
│   ├── Capacity errors: InsufficientInstanceCapacity, SkuNotAvailable/AllocationFailed, quota exceeded (vCPU quotas per family/region)
│   ├── Availability design: AZ placement, placement groups (cluster/partition/spread), availability sets (fault/update domains) vs availability zones vs zone-redundant scale sets [AZ]
│   └── Cost & licensing: BYOL, Hybrid Benefit, license-included Windows/SQL
│
├── 4. STORAGE & NETWORK ATTACHMENT (B → I)
│   ├── EBS volumes (root & data), instance store (ephemeral NVMe) [AWS]; Managed Disks (OS/data), temp disk (ephemeral) [AZ]
│   ├── Snapshots & images; encryption defaults; resizing volumes + filesystems [OS]
│   ├── ENIs/NICs: multiple NICs, secondary IPs, EIP/public IP, source/dest check, IP forwarding
│   └── Cross-link: module 08 (storage), module 09 (networking)
│
├── 5. SCALING & HIGH AVAILABILITY (I → A)
│   ├── Launch templates / VMSS models; golden AMI vs bootstrap at boot trade-offs; immutable deployments
│   ├── EC2 Auto Scaling Groups [AWS]: desired/min/max, health checks (EC2 vs ELB), scaling policies (target tracking, step, simple, scheduled, predictive), cooldown/warmup, lifecycle hooks, instance refresh, warm pools, mixed instances policy, termination policies, AZ rebalancing
│   ├── Azure VM Scale Sets [AZ]: Uniform vs Flexible orchestration, autoscale rules/profiles, instance repair, rolling upgrades, scale-in policies, zone balancing, overprovisioning
│   ├── Integrating with load balancers & health probes; graceful draining; deployment strategies on fleets
│   ├── Stateless design, session handling, externalized state [SE]
│   ├── Metrics that drive scaling: CPU, request count per target, queue depth, custom; anti-patterns (flapping, scaling too late)
│   └── Capacity planning, warm-up, load testing with scaling (k6/Locust) [PERF]
│
├── 6. OPERATIONS & MANAGEMENT (I → A)
│   ├── Patching: SSM Patch Manager, maintenance windows [AWS]; Azure Update Manager, automatic guest patching [AZ]
│   ├── Config & fleet ops: SSM (Run Command, State Manager, Inventory, Automation runbooks) [AWS]; Automation Account/Runbooks, Guest Configuration, Azure Arc [AZ]
│   ├── Backup & DR: AWS Backup / EBS snapshots / DLM / AMI backups; Azure Backup / VM snapshots / Azure Site Recovery
│   ├── Monitoring agents: CloudWatch agent (memory/disk metrics), Azure Monitor Agent + VM Insights
│   ├── Status checks & auto-recovery: EC2 system vs instance status checks, auto-recover alarms; Azure Resource Health, boot diagnostics, VM availability
│   ├── Maintenance events: scheduled events, live migration, host maintenance, Spot interruption handling
│   ├── Hardening: SG/NSG minimalism, IMDSv2 enforced, no public SSH, OS baseline, EDR/AV, disk encryption (EBS/KMS, Azure Disk Encryption/SSE/CMK), Defender/Inspector
│   └── Tagging, naming, lifecycle automation (stop dev VMs at night; Instance Scheduler / Automation)
│
├── 7. OTHER COMPUTE SERVICES (I)
│   ├── PaaS web hosting: Elastic Beanstalk, App Runner, Lightsail [AWS]; App Service (plans, slots, scaling, deployment slots, custom domains, TLS) [AZ]
│   ├── Batch compute: AWS Batch / Azure Batch; HPC (ParallelCluster / CycleCloud)
│   ├── Hybrid/edge: Outposts, Local Zones / Azure Local, Arc
│   ├── Windows workloads: AD join, RDP, licensing, IIS/.NET hosting
│   └── Decision matrix: VM vs PaaS vs container vs serverless (ties to module 11/13)
│
├── 8. UNDER THE HOOD (A) [OS] [PERF]
│   ├── How the VM gets scheduled onto a host; noisy neighbor; CPU steal; NUMA; huge pages
│   ├── Boot path in the cloud: image → block volume → firmware/UEFI → kernel → cloud-init; console logs
│   └── Network/storage virtualization effects on latency & throughput
│
└── 9. COMPUTE TROUBLESHOOTING (I → A)
    ├── Cannot connect (SSH/RDP): instance state, public IP/EIP, route + IGW, SG/NSG, NACL, OS firewall, sshd running/port, key/password/user, Bastion/SSM agent health, IP changed after stop/start, NSG priority conflicts
    ├── Status check failed / VM won't boot: console output & screenshot, boot diagnostics, rescue by detaching/attaching root volume (EC2) / repair VM & disk swap (Azure), fstab errors, kernel panic, full disk
    ├── Stuck pending/provisioning; capacity or quota errors; subnet IP exhaustion; AMI/image unavailable in region
    ├── Performance: CPU credits exhausted, steal time, memory pressure/swap, EBS/disk IOPS/throughput throttling, network bandwidth cap, noisy neighbor, wrong instance family
    ├── Scaling issues: ASG/VMSS not scaling (policy, cooldown, quota, AZ capacity, launch failures), instances killed by failed health checks, scaling flap, termination during deploy
    ├── User data/cloud-init failures: logs (/var/log/cloud-init*.log), script ran as root?, runs once vs every boot
    ├── Clock/time, DNS, proxy, and metadata service issues (IMDSv2 hop limit in containers)
    └── Windows-specific: RDP NLA, firewall, activation, disk, extension failures
```

## 2. LEVELED TABLE

| Level | Topics |
|---|---|
| (B) | VM lifecycle, images, key pairs/RDP, basic sizing, EBS/managed disks, SG/NSG attach, user data, billing states |
| (I) | Families/series, burstable credits, ASG/VMSS, launch templates, spot, Bastion/SSM, patching, backups, status checks, App Service/Beanstalk |
| (A) | Placement/NUMA/steal, instance refresh & warm pools, rescue procedures, capacity strategy, fleet automation, Arc/Outposts |

## 3. AWS ↔ AZURE MAPPING

| Concept | AWS | Azure |
|---|---|---|
| Virtual machine | EC2 instance | Virtual Machine |
| Image | AMI | Managed image / Compute Gallery image |
| Fleet scaling | Auto Scaling Group | VM Scale Set |
| Boot script | User data / cloud-init | Custom data / cloud-init / extensions |
| Remote access (no public SSH) | SSM Session Manager | Azure Bastion |
| Burstable | T-family | B-series |
| Spot | Spot Instances | Spot VMs |
| Patch mgmt | SSM Patch Manager | Update Manager |
| Backup | AWS Backup / snapshots | Azure Backup / snapshots |
| PaaS web | Elastic Beanstalk / App Runner | App Service |
| Console log | Get console output/screenshot | Boot diagnostics / serial console |

## 4. LABS (FREE-TIER-SAFE; ALWAYS TEARDOWN)

- [ ] L7.1 Launch smallest free-eligible Linux instance; SSH in; inspect IMDS; install nginx via user data; terminate
- [ ] L7.2 Create custom AMI; launch from it; compare golden-image vs bootstrap startup times
- [ ] L7.3 Build launch template + ASG behind a load balancer (2 AZs); run load; watch scale-out/in; test instance refresh
- [ ] L7.4 Resize an EBS volume and grow the filesystem online
- [ ] L7.5 Use SSM Session Manager (no inbound SSH); run Patch Manager scan
- [ ] L7.6 Azure: VM + Bastion + NSG + managed disk (via Learn sandbox or student sub); VMSS autoscale demo if allowed
- [ ] L7.7 Simulate CPU credit exhaustion on a burstable instance with stress-ng; observe CloudWatch metrics
- [ ] L7.8 Rescue exercise: break fstab, then fix by attaching the root volume to a helper instance

## 5. TROUBLESHOOTING DRILLS

- [ ] SSH timeout vs "connection refused" vs "permission denied (publickey)" — find the cause in each
- [ ] Status check 1/2 failed — diagnose via console output and rescue instance
- [ ] ASG launches then terminates instances in a loop (failed health check / bad user data / missing IAM)
- [ ] InsufficientInstanceCapacity — change AZ/family; design for flexibility
- [ ] Instance slow with low CPU: EBS throttling or credits
- [ ] Azure VM allocation failure; NSG blocking RDP; Bastion subnet misconfig
- [ ] IMDSv2 breaking an old app / container hop limit

## 6. CAPSTONE / DONE WHEN

- [ ] Deploy a resilient, autoscaling, patched, backed-up web tier across 2+ AZs in AWS and describe the Azure equivalent (and deploy it if access allows)
- [ ] Recover an unbootable instance in < 15 minutes using the rescue method
- [ ] Explain exactly what happens from "launch" click to SSH-ready

## 7. OFFICIAL SOURCES

Amazon EC2 User Guide · EC2 Auto Scaling docs · AWS Systems Manager docs · Compute Optimizer docs · Azure Virtual Machines docs · VM Scale Sets docs · Azure Bastion docs · Azure Update Manager docs · Azure App Service docs · AWS Well-Architected (Reliability/Performance) · Azure Architecture Center (VM reference architectures)
