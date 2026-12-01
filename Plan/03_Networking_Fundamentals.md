# 03 — NETWORKING FUNDAMENTALS (THE LANGUAGE OF EVERY OUTAGE)

> **Teaching contract (for ANY Claude session given this file):**
> This file lists WHAT to learn, not the explanations. Teach one leaf at a time, in file order, Basic → Intermediate → Advanced.
> For each leaf: plain-English concept + why it exists + analogy → exact verified command/config → line-by-line / flag-by-flag breakdown → tie-back → key takeaway → ⚠ NOTE → comparison tables.
> Comma-separated items on one line are separate leaf topics. Verify version-sensitive facts; never invent flags. Gap-check and add missing topics. Summary table + confirmation after each section.
> Levels: (B) (I) (A). Core tags: [OS] [CN] [DBMS] [DS/ALGO] [SE] [DM] [SEC] [PERF].
> Teaching style note: always connect each protocol to (1) the cloud construct that implements it and (2) the failure symptom it produces.

---

## 1. MINDMAP

```
NETWORKING FUNDAMENTALS
│
├── 1. MODELS & ENCAPSULATION (B)
│   ├── OSI 7 layers vs TCP/IP 4 layers; what each layer's PDU is (bit, frame, packet, segment/datagram, data) [CN]
│   ├── Encapsulation/decapsulation walk-through of one HTTP request
│   ├── Where cloud constructs live per layer (SG/NSG L3-4, ALB L7, NLB L4, route tables L3, DNS L7)
│   └── Troubleshooting by layer: bottom-up, top-down, divide-and-conquer
│
├── 2. LAYER 1–2: LINK (B → I)
│   ├── Ethernet frames, MAC addresses, switches (MAC table), hubs vs switches, broadcast/collision domains
│   ├── ARP (request/reply, cache, gratuitous ARP), neighbor discovery (IPv6)
│   ├── VLANs (802.1Q), trunks, STP overview, link aggregation
│   ├── MTU, jumbo frames, fragmentation, MSS clamping, path MTU discovery & black holes [CN]
│   ├── Overlay networks: VXLAN, GRE, IPsec encapsulation (cloud SDN foundation)
│   └── Wi-Fi basics (optional): SSID, WPA, channels
│
├── 3. LAYER 3: IP & ROUTING (B → A)
│   ├── IPv4 addressing: classes (history), CIDR notation, subnet masks, network/broadcast/host ranges
│   ├── Private ranges (RFC1918: 10/8, 172.16/12, 192.168/16), CGNAT 100.64/10, link-local 169.254/16 (cloud metadata IP), loopback 127/8, multicast
│   ├── Subnetting & supernetting: splitting, VLSM, planning non-overlapping VPC/VNet CIDRs (practice sets)
│   ├── IPv6: address structure, /64, SLAAC, dual-stack, cloud IPv6 support
│   ├── ICMP: ping, traceroute mechanics (TTL), unreachable types, why ICMP blocks break PMTUD
│   ├── Routing: routing table, default gateway, longest-prefix match [DS/ALGO] (tries), static vs dynamic routing, metrics, asymmetric routing
│   ├── Dynamic routing: RIP/OSPF concepts (I), BGP fundamentals (AS, peering, prefixes, path selection, anycast, route leaks/hijacks) (A)
│   ├── NAT: SNAT, DNAT, PAT, connection tracking, port exhaustion, hairpin NAT
│   └── DHCP: DORA, leases, options (DNS, gateway), cloud DHCP option sets
│
├── 4. LAYER 4: TRANSPORT (B → A)
│   ├── Ports, sockets, well-known ports table (22, 25, 53, 80, 110, 143, 443, 465/587, 993, 995, 1433, 3306, 3389, 5432, 6379, 8080, 27017, 9092...)
│   ├── TCP: 3-way handshake, 4-way close, state machine (SYN_SENT, ESTABLISHED, FIN_WAIT, TIME_WAIT, CLOSE_WAIT...), sequence/ack, retransmission/RTO, flow control (window), congestion control (slow start, CUBIC, BBR), keep-alive, Nagle, delayed ACK, RST vs FIN [CN] [DM] (state machine)
│   ├── UDP: connectionless, use cases (DNS, QUIC, VoIP, syslog), loss handling
│   ├── QUIC & HTTP/3 basics
│   ├── Connection behaviors: timeouts vs refused vs reset (what each tells you), half-open, SYN flood, backlog/accept queue
│   ├── Ephemeral port range, port exhaustion, TIME_WAIT accumulation, SNAT exhaustion
│   └── Performance: bandwidth-delay product, throughput vs latency, head-of-line blocking, packet loss effects [PERF]
│
├── 5. LAYER 7: APPLICATION PROTOCOLS (B → A)
│   ├── HTTP: request/response anatomy, methods, status code families (1xx–5xx and the ones that matter: 200, 201, 204, 301, 302, 304, 400, 401, 403, 404, 408, 409, 413, 429, 499(nginx), 500, 502, 503, 504), headers (Host, Authorization, Cache-Control, ETag, Cookie, Content-*, X-Forwarded-*, Forwarded), keep-alive, chunked, compression, redirects
│   ├── HTTP/1.1 vs HTTP/2 (multiplexing, HPACK) vs HTTP/3 (QUIC)
│   ├── Caching: Cache-Control, validation, CDN caching keys, Vary
│   ├── CORS, cookies (SameSite, Secure, HttpOnly), sessions, WebSockets, SSE, gRPC, REST vs GraphQL (overview)
│   ├── DNS in depth: hierarchy, resolvers (stub/recursive), authoritative, root/TLD, records (A, AAAA, CNAME, ALIAS/ANAME, MX, TXT, NS, SOA, SRV, PTR, CAA), TTL & caching layers, negative caching, glue, split-horizon, DNSSEC, DoH/DoT, EDNS client subnet, propagation myths, "it's always DNS" failure patterns
│   ├── TLS/SSL [SEC]: handshake 1.2 vs 1.3, certificates (X.509, chain, SAN, wildcard), CAs, trust stores, SNI, ALPN, cipher suites, forward secrecy, mTLS, OCSP/CRL, cert expiry/renewal, Let's Encrypt/ACME
│   ├── Email protocols overview: SMTP, IMAP, POP3; SPF/DKIM/DMARC (overview)
│   ├── Others: SSH, FTP/SFTP, NTP, LDAP, SNMP (overview), syslog, SMB/NFS
│   └── API protocols: REST semantics, idempotency, pagination, rate limiting headers, webhooks
│
├── 6. NETWORK DEVICES & SERVICES (B → I)
│   ├── Routers, switches, firewalls (stateless vs stateful; NGFW), IDS/IPS, proxies (forward vs reverse vs transparent)
│   ├── Load balancers: L4 vs L7, algorithms (round robin, weighted, least connections, hash/consistent hashing [DS/ALGO]), health checks, sticky sessions, connection draining, DSR, proxy protocol, X-Forwarded-For handling
│   ├── CDNs, WAFs, API gateways, service meshes (overview), NAT gateways, bastions
│   ├── VPN: IPsec (IKE phases), SSL VPN, WireGuard; site-to-site vs client VPN; route-based vs policy-based
│   ├── Private connectivity: leased lines, Direct Connect/ExpressRoute concepts, peering, IXPs
│   └── DMZ, network segmentation, zero trust networking [SEC]
│
├── 7. NETWORK SECURITY (I) [SEC]
│   ├── Defense in depth, security zones, least-privilege rules, default deny
│   ├── DDoS (volumetric, protocol, application), amplification, mitigation (rate limit, scrubbing, anycast)
│   ├── Common attacks: spoofing, MITM, DNS poisoning, SYN flood, port scans; mitigations
│   └── Logging: flow logs, firewall logs, DNS logs, WAF logs
│
├── 8. TOOLKIT (B → A)
│   ├── Reachability/path: ping, traceroute, tracepath, mtr
│   ├── DNS: dig (+trace, +short, @server, ANY/types), nslookup, host, resolvectl
│   ├── HTTP/TLS: curl (-v, -I, -k, --resolve, -w timings, --connect-to), httpie, openssl s_client / x509, testssl.sh
│   ├── Sockets/ports: ss, netstat, lsof -i, nc, nmap (scan types, safe use), telnet-style tests
│   ├── Capture: tcpdump (filters, -nn, -w, -r), Wireshark/tshark (display filters, follow stream, TLS decryption with key log)
│   ├── Throughput/latency: iperf3, ping flood caution, hping (A)
│   └── Reading a packet capture: handshake, retransmissions, RST, zero window, DNS queries, TLS alerts
│
├── 9. NETWORK TROUBLESHOOTING METHOD (I → A)
│   ├── Packet-flow thinking: source → DNS → route → firewall/SG → NAT → destination listener → return path
│   ├── Symptom decoder: timeout (drop/filter/route), connection refused (no listener/REJECT), reset (app/proxy/firewall), TLS handshake failure, slow (loss/MTU/DNS/handshake), intermittent (LB health/ephemeral ports/conntrack)
│   ├── Isolation techniques: test from multiple vantage points, curl --resolve, bypass LB/CDN, compare working vs failing path
│   └── Documenting findings; writing a network incident timeline
│
└── 10. DESIGN SKILLS (I → A)
    ├── CIDR planning, avoiding overlap with on-prem/partners/other clouds
    ├── Public vs private subnet design, egress control, shared services segments
    ├── DNS architecture (public/private/hybrid), certificate lifecycle design
    └── Latency budgeting and geography
```

## 2. LEVELED TABLE

| Level | Topics |
|---|---|
| (B) | OSI/TCP-IP, IP/CIDR/subnetting, ports, TCP vs UDP, DNS basics, HTTP basics, TLS basics, ping/curl/dig |
| (I) | TCP states, NAT/PAT, MTU, routing tables, LB algorithms, proxies, VPN basics, DNS records/TTL, TLS handshake, tcpdump basics |
| (A) | BGP/anycast, congestion control, QUIC, pcap analysis, port exhaustion, PMTUD black holes, mTLS/PKI, advanced DNS |

## 3. LABS (FREE, LOCAL)

- [ ] L3.1 Subnetting workbook: 50 problems; then design CIDR for a 3-tier, 3-AZ VPC and a hub-spoke VNet plan
- [ ] L3.2 Capture a full HTTPS request in Wireshark: ARP/DNS/TCP/TLS/HTTP; annotate each packet
- [ ] L3.3 Run a local DNS server (dnsmasq/CoreDNS/BIND), create records, test caching & TTL with dig
- [ ] L3.4 Create your own CA; issue a cert; configure nginx with TLS; test with openssl and curl; try expired/wrong-host certs
- [ ] L3.5 Build a Linux router/NAT lab with network namespaces (3 namespaces, 2 subnets)
- [ ] L3.6 Put nginx or HAProxy in front of 3 backends: algorithms, health checks, draining
- [ ] L3.7 Use Cisco Packet Tracer (free NetAcad course) or GNS3 for routing/VLAN labs [verify]
- [ ] L3.8 Simulate packet loss/latency with `tc netem`; observe TCP behavior
- [ ] L3.9 Use `curl -w` timing format to build a latency breakdown script (DNS/connect/TLS/TTFB/total)

## 4. TROUBLESHOOTING DRILLS

- [ ] Timeout vs refused vs reset — reproduce each, explain the difference
- [ ] DNS returns old IP after change (TTL/caches); NXDOMAIN negative caching
- [ ] Certificate name mismatch / expired / incomplete chain
- [ ] MTU black hole over a VPN/tunnel (small pages OK, large hang)
- [ ] Ephemeral port exhaustion with many short connections; TIME_WAIT pileup
- [ ] Asymmetric routing causing stateful firewall drops
- [ ] Overlapping CIDR between two networks
- [ ] Load balancer marking healthy targets unhealthy (wrong path/port/host header)
- [ ] 502/503/504 triage matrix

## 5. CAPSTONE / DONE WHEN

- [ ] Subnet any CIDR in your head to /28 accuracy
- [ ] Walk a request through DNS→TCP→TLS→HTTP→response with commands to verify each stage
- [ ] Diagnose 5 unseen network faults from symptoms + captures in under 15 minutes each
- [ ] Explain NAT, TLS handshake, and TCP teardown on a whiteboard

## 6. OFFICIAL / FREE SOURCES

RFCs (791, 793, 1918, 8446, 9110, 9114, 9000…) · Cloudflare Learning Center · MDN Web Docs (HTTP) · High Performance Browser Networking (free online) · Wireshark User Guide · Julia Evans networking zines · Cisco Networking Academy intro courses · Beej's Guide to Network Programming · Microsoft Learn & AWS docs on virtual networking (cross-links to module 09)
