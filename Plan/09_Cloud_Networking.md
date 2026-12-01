# 09 — CLOUD NETWORKING (AWS VPC ↔ AZURE VNET, DNS, LOAD BALANCING, EDGE, HYBRID)

> **Teaching contract (for ANY Claude session given this file):**
> This file lists WHAT to learn, not the explanations. Teach one leaf at a time, in file order, Basic → Intermediate → Advanced.
> For each leaf: plain-English concept + why it exists + analogy → exact verified CLI/IaC/console steps → flag-by-flag breakdown → tie-back to module 03 → key takeaway → ⚠ NOTE → AWS ↔ Azure comparison table.
> Comma-separated items on one line are separate leaf topics. Verify service names, limits, SKUs, and defaults against current docs; never invent. Gap-check and add missing topics. Summary table + confirmation after each section.
> Levels: (B) (I) (A). Cloud tags: [AWS] [AZ] [BOTH]. Core tags: [CN] [SEC] [PERF] [DS/ALGO].
> This module is where "the flow from user to server" becomes concrete. Always draw the packet path for each scenario.

---

## 1. MINDMAP

```
CLOUD NETWORKING
│
├── 1. VIRTUAL NETWORK CORE (B → I)
│   ├── AWS VPC [AWS]
│   │   ├── VPC (regional), primary & secondary CIDRs, default VPC vs custom, IPv6 CIDRs, tenancy
│   │   ├── Subnets (AZ-scoped), public vs private (defined by route to IGW), reserved addresses (first 4 + last 1), subnet sizing & IP exhaustion
│   │   ├── Route tables (main vs custom, local route, longest prefix match, route propagation), gateway/edge route tables
│   │   ├── Internet Gateway, Egress-only IGW, NAT Gateway (public/private, per-AZ design, port limits 55k per dest) vs NAT instance, Elastic IPs, public IPv4 charges
│   │   ├── ENIs, secondary IPs, source/dest check, ENA/EFA, enhanced networking, MTU (9001 vs 1500 paths)
│   │   ├── DHCP option sets, VPC DNS (enableDnsSupport/enableDnsHostnames), Route 53 Resolver (.2 address, endpoints, rules)
│   │   └── VPC sharing (RAM), IPAM (overview), prefix lists
│   ├── Azure VNet [AZ]
│   │   ├── VNet (regional), address space(s), subnets (not AZ-scoped; zonal resources inside), reserved addresses (5), delegated subnets, special subnets (GatewaySubnet, AzureBastionSubnet, AzureFirewallSubnet)
│   │   ├── System routes, user-defined routes (UDR), BGP-learned routes, route table association, next hop types (VirtualAppliance, VirtualNetworkGateway, Internet, None), effective routes
│   │   ├── Public IP (Standard/Basic retirement, zones, static/dynamic), Public IP prefix, NAT Gateway (outbound SNAT, idle timeout, subnet attach), default outbound access retirement [verify current]
│   │   ├── NICs, accelerated networking, IP forwarding, multiple IPs
│   │   ├── DNS: Azure-provided DNS (168.63.129.16), custom DNS servers, Azure DNS Private Resolver, private DNS zones & VNet links
│   │   └── Virtual Network Manager (overview), IPAM (overview)
│   └── Core comparison: regional scope vs AZ scope, subnet semantics, default outbound behavior, default security posture
│
├── 2. TRAFFIC FILTERING & SECURITY (B → A) [SEC]
│   ├── AWS: Security Groups (stateful, allow-only, SG referencing, default SG, rule limits, ENI-level), Network ACLs (stateless, numbered rules, ephemeral ports, allow+deny), AWS Network Firewall, Route 53 Resolver DNS Firewall, WAF, Shield Standard/Advanced, Firewall Manager, VPC Flow Logs, Traffic Mirroring, Network Access Analyzer, Reachability Analyzer
│   ├── Azure: NSGs (stateful, priorities, default rules, service tags, application security groups (ASGs), subnet & NIC association, augmented rules), Azure Firewall (Standard/Premium, rules: DNAT/network/application, FQDN filtering, threat intel, Firewall Policy, forced tunneling), WAF (on App Gateway/Front Door), DDoS Protection, NSG flow logs / VNet flow logs, Network Watcher tools
│   ├── Concepts: stateful vs stateless filtering, rule ordering/priority, implicit deny, east-west vs north-south, micro-segmentation, egress filtering
│   └── Design patterns: 3-tier SG chaining, bastion patterns, inspection VPC/hub firewall, centralized egress
│
├── 3. VPC/VNET CONNECTIVITY (I → A)
│   ├── Peering: VPC peering (non-transitive, no overlapping CIDR, cross-account/region), VNet peering (global, gateway transit, use remote gateway)
│   ├── Hub-and-spoke: AWS Transit Gateway (attachments, route tables, propagation, inter-region peering), Cloud WAN (overview) ↔ Azure hub VNet + Firewall, Virtual WAN (hubs, routing intent)
│   ├── Private service access: AWS PrivateLink / Interface endpoints, Gateway endpoints (S3, DynamoDB), endpoint policies, private DNS ↔ Azure Private Endpoint / Private Link, service endpoints, private DNS zone integration, NSG/UDR behavior with private endpoints
│   ├── Hybrid: Site-to-Site VPN (IPsec, BGP vs static, tunnels, accelerated), Client VPN / Point-to-site, Direct Connect (DX, VIFs, LAG, DX Gateway, resiliency models) ↔ VPN Gateway (SKUs, active-active, zone-redundant), ExpressRoute (circuits, peerings, Global Reach, FastPath)
│   ├── Cross-cloud connectivity (AWS ↔ Azure) overview: VPN, partner interconnect options
│   ├── Overlapping CIDR solutions: NAT, PrivateLink, re-IP planning
│   └── Network design: CIDR planning, IP address management, multi-account/subscription network strategy, shared services, isolation boundaries
│
├── 4. DNS (B → A) [CN]
│   ├── Route 53: hosted zones (public/private), record types, alias records, routing policies (simple, weighted, latency, failover, geolocation, geoproximity, multivalue, IP-based), health checks, TTL strategy, traffic flow, Resolver (inbound/outbound endpoints, rules), DNSSEC, domain registration, query logging
│   ├── Azure DNS: public zones, private zones (auto-registration, VNet links), alias records, Traffic Manager (priority/weighted/performance/geographic/multivalue/subnet), DNS Private Resolver, Front Door DNS patterns
│   ├── Hybrid DNS designs (on-prem ↔ cloud), split-horizon, private endpoint DNS pitfalls, CNAME at apex solutions
│   └── Failure patterns: TTL too high for failover, missing private zone link, resolver loops, stale caches
│
├── 5. LOAD BALANCING & APPLICATION DELIVERY (B → A)
│   ├── AWS Elastic Load Balancing: ALB (L7: listeners, rules, host/path/header/query routing, target groups: instance/IP/Lambda, health checks, stickiness, slow start, auth via OIDC/Cognito, WAF integration, HTTP/2/gRPC, WebSockets, access logs), NLB (L4: static IP/EIP, TLS termination, preserve client IP, cross-zone, PrivateLink provider), GWLB (appliance insertion/GENEVE), Classic (legacy), connection draining/deregistration delay, idle timeout, cross-zone load balancing defaults
│   ├── Azure: Load Balancer (Standard, public/internal, rules, probes, outbound rules, HA ports, floating IP, cross-region LB), Application Gateway (v2, listeners, routing rules, backend pools, HTTP settings, probes, WAF v2, autoscale, rewrite rules, end-to-end TLS, AGIC), Front Door (global L7, anycast, routing, caching, WAF, Private Link origins), Traffic Manager (DNS-based)
│   ├── Global edge: CloudFront (distributions, origins, behaviors, cache policies, OAC, invalidation, functions/Lambda@Edge, signed URLs/cookies, geo restriction, field-level encryption) ↔ Azure Front Door / Azure CDN; AWS Global Accelerator ↔ Front Door anycast
│   ├── TLS: ACM certificates (DNS validation, renewal) ↔ App Service Managed Certs / Key Vault certificates; SNI; TLS policies/security policies; mTLS on ALB/App Gateway
│   ├── Choosing a LB: L4 vs L7, internal vs internet-facing, regional vs global, protocol support, IP preservation, cost
│   └── Operations: health check design, deploy patterns (blue/green, weighted, canary via listener rules), capacity/scaling of LBs, pre-warming myths, access log analysis
│
├── 6. OBSERVABILITY FOR NETWORKS (I → A)
│   ├── Flow logs: VPC Flow Logs fields (srcaddr, dstaddr, action ACCEPT/REJECT, flags), destinations (CloudWatch/S3/Firehose), Athena queries; Azure NSG/VNet flow logs + Traffic Analytics
│   ├── Packet-level: Traffic Mirroring, tcpdump on instances, Network Watcher packet capture, connection monitor
│   ├── Reachability tools: Reachability Analyzer, Network Access Analyzer; IP flow verify, next hop, effective security rules, Connection Troubleshoot
│   ├── Load balancer logs/metrics: ALB access logs (error fields, target_status_code vs elb_status_code), NLB metrics; App Gateway/Front Door logs, health probe status
│   └── DNS logs: Route 53 query logging, Resolver query logs, Azure DNS analytics
│
├── 7. PERFORMANCE & LIMITS (A) [PERF]
│   ├── Bandwidth limits per instance/VM size, flow limits, packets per second, NAT GW/SNAT port allocation, connection tracking limits, cross-AZ latency, MTU/MSS effects over peering/VPN/DX
│   ├── Placement groups, accelerated networking, ENA/EFA, jumbo frames, TCP tuning in cloud
│   └── Data transfer cost model: intra-AZ, cross-AZ, cross-region, internet egress, NAT processing, PrivateLink charges
│
├── 8. REFERENCE ARCHITECTURES (I → A)
│   ├── 3-tier web app (public ALB/App Gateway → private app → private DB) across 2–3 zones
│   ├── Hub-and-spoke with centralized egress/inspection
│   ├── Multi-account/subscription network with shared services & private endpoints
│   ├── Hybrid: on-prem ↔ cloud with dual VPN/DX or ExpressRoute and DNS
│   ├── Multi-region active-active & failover with global traffic management
│   └── Zero-trust style: no public IPs, private endpoints, identity-based access
│
└── 9. NETWORK TROUBLESHOOTING PLAYBOOK (I → A)
    ├── Universal decision tree for "A can't reach B": 1) DNS resolves? 2) correct IP/route? 3) source SG/NSG egress 4) NACL/UDR/firewall 5) destination SG/NSG ingress 6) OS firewall 7) service listening on right port/interface 8) return path/asymmetry 9) NAT/SNAT limits 10) MTU 11) app-level (TLS/auth)
    ├── Internet access from private subnet fails: NAT GW route, NAT in correct AZ/public subnet, EIP, NACL ephemeral ports, SG egress, DNS, SNAT exhaustion (Azure), default outbound changes
    ├── Cannot reach public instance: IGW attached? route 0.0.0.0/0? public IP? SG/NSG/NACL, OS firewall
    ├── Peering/TGW/VWAN issues: missing routes on both sides, overlapping CIDRs, transitive routing expectation, route table association/propagation, SG references across peers, DNS resolution across VPCs
    ├── Private Endpoint/PrivateLink DNS resolves to public IP (missing private zone/link or conditional forwarder)
    ├── Load balancer: 502 (bad gateway: target closed/invalid response), 503 (no healthy targets/ capacity), 504 (target timeout vs idle timeout mismatch), health check failing (path/port/SG/host header/redirect), uneven distribution, client IP loss, TLS errors, WebSocket drops
    ├── VPN/DX/ExpressRoute: tunnel down (IKE/phase mismatch, PSK, NAT-T, overlapping selectors), BGP not established (ASN/IPs/timers), route not advertised, MTU black hole, asymmetric routing
    ├── DNS: wrong answer, NXDOMAIN, stale TTL, split-horizon mismatch, resolver endpoint SG, forwarding loops
    └── Performance: high latency (cross-region path), packet loss, throughput cap (instance bandwidth burst), retransmissions (pcap), NAT bottleneck
```

## 2. LEVELED TABLE

| Level | Topics |
|---|---|
| (B) | VPC/VNet, subnets, route tables, IGW/public IP, NAT GW, SG/NSG, basic ALB/Azure LB, Route 53/Azure DNS basics |
| (I) | NACL, UDR, peering, endpoints/Private Endpoints, ALB rules, App Gateway, CloudFront/Front Door, flow logs, VPN, DNS policies, TLS/ACM |
| (A) | Transit Gateway/vWAN, Direct Connect/ExpressRoute, BGP, hybrid DNS, inspection architectures, SNAT/NAT limits, MTU, multi-region traffic engineering |

## 3. AWS ↔ AZURE MAPPING

| Concept | AWS | Azure |
|---|---|---|
| Virtual network | VPC | VNet |
| Instance firewall | Security Group | NSG (+ ASG) |
| Subnet firewall | NACL | NSG on subnet |
| Static routing control | Route tables | Route tables / UDR |
| Internet access | IGW + public IP | Public IP / default outbound / NAT Gateway |
| Managed NAT | NAT Gateway | NAT Gateway |
| Private connectivity to PaaS | Gateway/Interface endpoints, PrivateLink | Service endpoints, Private Endpoint |
| Hub connectivity | Transit Gateway / Cloud WAN | Virtual WAN / hub VNet |
| DNS | Route 53 | Azure DNS / Private DNS / Private Resolver |
| L7 LB | ALB | Application Gateway |
| L4 LB | NLB | Load Balancer |
| Global L7/CDN | CloudFront | Front Door / CDN |
| Global anycast TCP/UDP | Global Accelerator | Front Door (L7) / cross-region LB |
| WAF | AWS WAF | Azure WAF |
| DDoS | Shield | DDoS Protection |
| Managed firewall | Network Firewall | Azure Firewall |
| Flow logs | VPC Flow Logs | NSG/VNet Flow Logs |
| Path analysis | Reachability Analyzer | Network Watcher |
| Dedicated line | Direct Connect | ExpressRoute |
| VPN | Site-to-Site VPN | VPN Gateway |

## 4. LABS (FREE-TIER-SAFE: WATCH NAT GW / LB / FIREWALL / VPN HOURLY COSTS — TEAR DOWN SAME DAY)

- [ ] L9.1 Build a custom VPC: 2 AZs, public + private subnets, IGW, route tables, SGs; launch a web server and a private host; verify each flow
- [ ] L9.2 Add NAT Gateway for private egress (short-lived!); compare with a NAT instance or VPC endpoint for S3
- [ ] L9.3 Create an ALB with two targets; test path/host rules, health checks, deregistration delay; read access logs
- [ ] L9.4 Enable VPC Flow Logs; query ACCEPT/REJECT patterns with Athena or CloudWatch Insights; correlate with a blocked connection
- [ ] L9.5 Peer two VPCs; show non-transitive behavior; fix route tables; add Route 53 private zone sharing
- [ ] L9.6 Gateway endpoint to S3 with endpoint policy; prove traffic bypasses NAT
- [ ] L9.7 Route 53: weighted & failover records with health checks; observe TTL effects
- [ ] L9.8 Azure (sandbox/student): VNet + subnets + NSG + UDR; effective routes/rules; Network Watcher IP flow verify & next hop; private endpoint + private DNS zone
- [ ] L9.9 Local simulation: two Linux namespaces + router + NAT to mimic VPC routing

## 5. TROUBLESHOOTING DRILLS

- [ ] Private instance can't reach internet — five different root causes
- [ ] Public ALB returns 502/503/504 — reproduce each, fix each
- [ ] Peering set up but ping fails — find missing piece
- [ ] NACL ephemeral-port mistake breaking return traffic
- [ ] Private endpoint resolves to public IP; fix DNS
- [ ] Azure SNAT port exhaustion symptom & fix with NAT Gateway
- [ ] Asymmetric routing via firewall appliance
- [ ] Health check passes manually but fails from LB (host header/redirect/SG)
- [ ] Overlapping CIDR between VPC and on-prem

## 6. CAPSTONE / DONE WHEN

- [ ] Design, build (IaC later in module 12), and document a 3-tier, multi-AZ, private-by-default network in AWS and describe the Azure equivalent with exact service mapping
- [ ] Given a connectivity failure, produce a root cause using the decision tree and flow logs in < 15 minutes
- [ ] Explain every hop of the request flow in module 01 in terms of the concrete cloud components built here

## 7. OFFICIAL SOURCES

Amazon VPC User Guide · Elastic Load Balancing docs · Route 53 Developer Guide · CloudFront docs · Transit Gateway & PrivateLink docs · AWS Whitepaper "Building a Scalable and Secure Multi-VPC Network Infrastructure" · Azure Virtual Network docs · Azure Load Balancer / Application Gateway / Front Door docs · Azure DNS docs · Azure Network Watcher docs · Azure Architecture Center (hub-spoke, network security) · Cloud Adoption Framework networking guidance
