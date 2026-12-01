# 01 — CLOUD INTERNALS & THE FULL REQUEST FLOW (USER → SERVER → BACKEND)

> **Teaching contract (for ANY Claude session given this file):**
> This file lists WHAT to learn, not the explanations. Teach one leaf at a time, in file order, Basic → Intermediate → Advanced.
> For each leaf: plain-English concept + why it exists + analogy → exact verified command/config → line-by-line breakdown → tie-back to earlier modules → key takeaway → ⚠ NOTE → AWS ↔ Azure comparison.
> Comma-separated items on one line are separate leaf topics. Verify version-sensitive facts with official docs/web search; never invent. Gap-check and add missing topics. Summary table + confirmation after each section.
> Levels: (B) (I) (A). Cloud tags: [AWS] [AZ] [BOTH]. Core tags: [OS] [CN] [DBMS] [DS/ALGO] [SE] [DM] [SEC] [PERF].
> **Special goal of this module:** the learner must be able to narrate, from memory, every hop a request takes from a human's device to the database and back, and name what can fail at each hop and which tool reveals it.
> Teach this module TWICE: first pass overview (Weeks 1–2), second pass deep with real traces after Phase 3.

---

## 1. MINDMAP

```
CLOUD INTERNALS & REQUEST FLOW
│
├── 1. WHAT CLOUD COMPUTING IS (B)
│   ├── NIST essential characteristics: on-demand self-service, broad network access, resource pooling, rapid elasticity, measured service
│   ├── Service models: IaaS, PaaS, FaaS/serverless, SaaS, CaaS; responsibility stack per model
│   ├── Deployment models: public, private, hybrid, multi-cloud, community, edge
│   ├── Shared responsibility model [SEC]: AWS "of the cloud vs in the cloud", Azure responsibility matrix
│   ├── Economics: CapEx vs OpEx, pay-per-use, elasticity vs over-provisioning, TCO
│   └── Cloud-native principles: 12-factor [SE], immutable infra, automation, design for failure
│
├── 2. PHYSICAL INFRASTRUCTURE (B → I)
│   ├── Data center anatomy: power (utility, UPS, generators), cooling, racks, servers, cabling, physical security, fire suppression
│   ├── Data center network: top-of-rack, spine-leaf (Clos) fabric, east-west vs north-south traffic [CN]
│   ├── Hardware: commodity servers, custom silicon (AWS Nitro, Graviton, Trainium; Azure Cobalt, Maia, Azure Boost), GPUs/accelerators, NVMe, SmartNICs/DPUs
│   ├── Global footprint: Regions, Availability Zones (isolated facilities, low-latency links), paired regions (Azure), Availability Zone support varies by region
│   ├── Extended footprint: Local Zones, Wavelength, Outposts [AWS]; Edge Zones, Azure Local, Azure Arc [AZ]
│   ├── Edge network: Points of Presence, CDN edge caches, private backbone, submarine cables, internet exchanges/peering [CN]
│   ├── Special partitions: GovCloud, China regions, Azure Government, sovereign clouds, EU sovereignty
│   └── Region selection factors: latency, data residency/compliance, service availability, price, carbon, DR pairing
│
├── 3. VIRTUALIZATION & ISOLATION UNDER THE HOOD (I → A)
│   ├── CPU virtualization: ring model, VT-x/AMD-V, VM exits, hardware-assisted [OS]
│   ├── Hypervisors: Type 1 vs Type 2, KVM, Xen, Hyper-V; AWS Nitro system (Nitro cards + lightweight hypervisor); Azure host (Hyper-V + Azure Boost)
│   ├── Memory virtualization: EPT/NPT, ballooning, overcommit, NUMA [OS] [PERF]
│   ├── I/O virtualization: virtio, SR-IOV, SmartNIC offload, EBS/managed-disk as network block storage
│   ├── Noisy neighbor, CPU steal, burstable credits, dedicated hosts/tenancy, bare metal instances [PERF]
│   ├── MicroVMs & lightweight isolation: Firecracker (Lambda/Fargate), gVisor, Kata containers
│   ├── Containers vs VMs: namespaces/cgroups vs hardware virtualization; blast radius & security trade-offs [OS] [SEC]
│   └── Confidential computing (A): enclaves, SEV-SNP/TDX, Nitro Enclaves, Azure Confidential VMs
│
├── 4. CONTROL PLANE vs DATA PLANE (I → A)
│   ├── Definitions & why separation matters (availability, blast radius, static stability)
│   ├── What happens on "Launch VM": Console/CLI/SDK → HTTPS API → authN/authZ → validation/quota → placement/scheduler → host agent → hypervisor → network & storage attach → state updates → events/audit log
│   │   ├── AWS path: SigV4-signed request, IAM evaluation, EC2 control plane, placement, Nitro, ENI/EBS attach, CloudTrail event [SEC]
│   │   └── Azure path: Entra token (OAuth2/OIDC) → Azure Resource Manager → RBAC/Policy check → Resource Provider (Microsoft.Compute) → fabric controller/allocator → host → Activity Log
│   ├── Request signing & tokens: SigV4, bearer tokens, JWT claims, token lifetimes, clock skew [SEC]
│   ├── API semantics: REST/RPC, idempotency tokens, async operations & polling, eventual consistency in control plane, pagination, throttling (token bucket) [DS/ALGO]
│   ├── Resource model: ARNs vs Azure resource IDs, regions/global resources, tags, resource groups, dependencies
│   ├── Quotas/limits: soft vs hard, per-region, throttling errors (RequestLimitExceeded / 429), capacity errors
│   ├── Schedulers & placement: bin packing, anti-affinity, spread, capacity pools [DS/ALGO]
│   └── Audit & event trail: CloudTrail vs Azure Activity Log; "who did what, when"
│
├── 5. MULTI-TENANT NETWORKING (I → A)
│   ├── Overlay networks: VXLAN/encapsulation, mapping service, virtual switch/router in hypervisor/SmartNIC [CN]
│   ├── AWS: Nitro-based VPC data plane, ENIs, Hyperplane (NAT/NLB/PrivateLink internals, high level)
│   ├── Azure: SDN (Virtual Filtering Platform), VNet as overlay, accelerated networking
│   ├── Tenant isolation guarantees, address overlap across customers, metadata endpoint 169.254.169.254 / 168.63.129.16
│   └── Packet path VM→VM, VM→internet, VM→service endpoint, VM→on-prem
│
├── 6. STORAGE UNDER THE HOOD (I → A)
│   ├── Block: network-attached volumes, replication within AZ, snapshots to object store, IOPS/throughput/latency [PERF]
│   ├── Object: key→blob namespace, distributed metadata, replication/erasure coding, durability math (11 nines), strong read-after-write consistency [DS/ALGO] [DBMS]
│   ├── File: distributed file systems, NFS/SMB gateways, locking & consistency
│   ├── Azure Storage architecture: front end, partition layer, stream layer; LRS/ZRS/GRS replication
│   └── Why replication ≠ backup
│
├── 7. GLOBAL TRAFFIC SERVICES (B → I)
│   ├── DNS as global directory: Route 53 / Azure DNS, anycast authoritative servers [CN]
│   ├── CDN: CloudFront / Azure Front Door (+CDN); edge cache, origin shield, cache keys, invalidation
│   ├── Global routing: Global Accelerator, Traffic Manager, Front Door; latency/geo/weighted/failover policies
│   └── DDoS & WAF at the edge: AWS Shield/WAF, Azure DDoS Protection/WAF [SEC]
│
├── 8. ★ END-TO-END REQUEST FLOW — "USER TYPES https://app.example.com" ★ (B → A)
│   ├── Step 1 Client: URL parsing, HSTS, browser cache, service worker, connection reuse, HTTP/2–3 [CN]
│   ├── Step 2 DNS resolution: stub → recursive resolver → root → TLD → authoritative; records (A/AAAA/CNAME/ALIAS), TTL, negative caching, CNAME at apex issue, geo/latency/failover routing, private DNS vs public DNS [CN]
│   ├── Step 3 Routing to the edge: IP anycast, BGP, nearest PoP, internet path, packet loss/latency sources
│   ├── Step 4 Connection setup: TCP 3-way handshake, TLS 1.2/1.3 handshake, SNI, ALPN, cert chain validation, OCSP, QUIC/HTTP3 alternative [SEC] [CN]
│   ├── Step 5 Edge services: DDoS filtering, WAF rules, bot control, CDN cache hit/miss, origin selection, edge compute (Lambda@Edge/CloudFront Functions; Front Door rules)
│   ├── Step 6 Entry to the region: public IP / anycast IP → internet gateway (AWS) / public IP + Azure edge → load balancer
│   ├── Step 7 Load balancing: L4 (NLB / Azure LB) vs L7 (ALB / Application Gateway); listener rules, target groups/backend pools, health checks, algorithms, stickiness, connection draining, TLS termination vs passthrough, cross-zone balancing
│   ├── Step 8 Network policy en route: route tables/UDRs, security groups/NSGs, NACLs, host firewall, NAT, private subnets, endpoints
│   ├── Step 9 Compute: VM / container / pod / function; reverse proxy (nginx/envoy), app server, runtime, thread/worker model, request queueing [OS] [PERF]
│   ├── Step 10 App logic: authN/authZ (session, JWT, OAuth), input validation, rate limiting, feature flags, config & secrets retrieval (Secrets Manager / Key Vault, IMDS/managed identity)
│   ├── Step 11 Caching layer: in-process, Redis (ElastiCache/Azure Cache), CDN; cache-aside, TTL, stampede [DS/ALGO] [PERF]
│   ├── Step 12 Data layer: connection pool, DB proxy, primary/replica routing, query execution, locks, transactions, storage I/O [DBMS]
│   ├── Step 13 Async side-paths: queues/topics/streams, workers, scheduled jobs, event-driven fan-out
│   ├── Step 14 Egress calls: other services, third-party APIs, NAT gateway, private endpoints, DNS inside VPC/VNet
│   ├── Step 15 Response path: status codes, headers, compression, cache-control, streaming, TLS back to client, CDN caching of response
│   ├── Step 16 Observability at every hop: access logs, metrics, traces, request IDs, flow logs, WAF logs, DNS query logs
│   └── Step 17 Failure map: for each step list symptoms (timeouts, 4xx/5xx, TLS errors, slow TTFB), likely causes, first diagnostic command, relevant cloud log
│
├── 9. ARCHITECTURE PATTERNS (I)
│   ├── Monolith, 3-tier, microservices, SOA, serverless, event-driven, CQRS/event sourcing, strangler fig, sidecar, API gateway/BFF, cell-based [SE]
│   ├── Stateless vs stateful; externalizing state; sessions; idempotency
│   └── Sync vs async communication, coupling, backpressure
│
├── 10. SCALING & AVAILABILITY THEORY (I → A)
│   ├── Vertical vs horizontal scaling; autoscaling signals; scale-in safety
│   ├── Availability math: nines, composite SLAs, serial vs parallel dependencies
│   ├── CAP/PACELC, consistency models, replication topologies [DBMS]
│   ├── Little's Law, queueing, utilization vs latency knee, tail latency (p99), retry amplification [PERF]
│   ├── Failure domains: instance, rack, AZ, region, service, account; blast radius
│   └── Health checks, graceful shutdown, draining, rolling vs blue/green
│
└── 11. CLOUD OPERATING MODEL (B)
    ├── Account/subscription strategy, environments (dev/stage/prod), landing zones
    ├── Shared services, platform teams, DevOps/SRE roles, on-call
    └── Cost model & chargeback basics
```

## 2. LEVELED TABLE

| Level | Topics |
|---|---|
| (B) | NIST traits, service/deployment models, shared responsibility, Regions/AZs/edge, DNS→TLS→LB→app→DB flow at overview level, scaling basics |
| (I) | Hypervisors/Nitro, control vs data plane, request signing, quotas, overlay networks, storage replication, CDN/global routing, patterns, availability math |
| (A) | Microvms & confidential computing, placement internals, packet path internals, queueing/tail latency, full step-by-step failure map with real traces |

## 3. AWS ↔ AZURE MAPPING (names only — compare during teaching)

| Concept | AWS | Azure |
|---|---|---|
| Geography | Region / AZ | Region / Availability Zone / region pair |
| Control plane front door | AWS APIs + IAM + CloudTrail | Azure Resource Manager + Entra + Activity Log |
| Hypervisor stack | Nitro | Hyper-V + Azure Boost |
| Global DNS | Route 53 | Azure DNS / Traffic Manager |
| CDN / global edge | CloudFront, Global Accelerator | Front Door, Azure CDN |
| L7 LB | ALB | Application Gateway |
| L4 LB | NLB | Azure Load Balancer |
| Edge security | Shield, WAF | DDoS Protection, WAF |

## 4. HANDS-ON LABS (FREE / LOCAL FIRST)

- [ ] L1.1 Trace a request with `dig +trace`, `curl -v --trace-time`, `openssl s_client -connect host:443 -servername host`, `mtr`, `traceroute`
- [ ] L1.2 Use browser DevTools Network tab timing waterfall (DNS, connect, TLS, TTFB, download) on 5 sites; note CDN headers
- [ ] L1.3 Run a local 3-tier lab with Docker Compose (nginx → app → postgres + redis); capture traffic with `tcpdump`; map each hop
- [ ] L1.4 Deploy the same stack in AWS (EC2 + ALB + RDS) and examine CloudTrail events for each API call
- [ ] L1.5 Microsoft Learn sandbox: create a VM/App Service and read the Activity Log
- [ ] L1.6 Draw the full flow diagram for AWS and Azure (Mermaid) with failure points annotated
- [ ] L1.7 Calculate composite availability for a 3-tier design with real SLAs

## 5. TROUBLESHOOTING DRILLS

- [ ] "Site unreachable": isolate DNS vs TCP vs TLS vs LB vs app using only `dig`, `curl -v`, `openssl`
- [ ] Break DNS TTL and observe failover delay
- [ ] Expired/mismatched certificate behavior at LB vs at app
- [ ] 502 vs 503 vs 504: reproduce each at the load balancer and explain the difference
- [ ] Trigger throttling (429 / RequestLimitExceeded) via a CLI loop; implement backoff

## 6. CAPSTONE / DONE WHEN

- [ ] Whiteboard the 17-step flow from memory for both AWS and Azure
- [ ] For any hop, name 3 failure modes, 1 command, 1 log source
- [ ] Explain control plane vs data plane with an outage example
- [ ] Explain why a region-wide control-plane issue may not take down running workloads

## 7. OFFICIAL SOURCES

AWS Well-Architected & Whitepapers ("Overview of AWS", "AWS Security Overview", Nitro system docs) · AWS Builders' Library · Azure Architecture Center · Azure Resource Manager overview · Microsoft Learn: Describe cloud concepts · Cloudflare Learning Center (DNS/TLS/HTTP) · Julia Evans zines (networking, DNS) · RFCs for DNS/TCP/TLS/HTTP
