# 14 — OBSERVABILITY & INCIDENT RESPONSE (THE CORE OF "FIXING PRODUCTION WITH EASE")

> **Teaching contract (for ANY Claude session given this file):**
> This file lists WHAT to learn, not the explanations. Teach one leaf at a time, in file order, Basic → Intermediate → Advanced.
> For each leaf: plain-English concept + why it exists + analogy → exact verified queries/commands/config (Logs Insights, KQL, PromQL, CLI) → line-by-line breakdown → tie-back → key takeaway → ⚠ NOTE → AWS ↔ Azure comparison table.
> Comma-separated items on one line are separate leaf topics. Verify service names, query syntax, retention/pricing details against current docs; never invent. Gap-check and add missing topics. Summary table + confirmation after each section.
> Levels: (B) (I) (A). Cloud tags: [AWS] [AZ] [BOTH]. Core tags: [PERF] [DS/ALGO] [SE] [OS] [CN].
> This module is practiced with simulated incidents (Teach → Break → Detect → Mitigate → Postmortem). Re-run it after module 16 drills.

---

## 1. MINDMAP

```
OBSERVABILITY & INCIDENT RESPONSE
│
├── 1. OBSERVABILITY FUNDAMENTALS (B → I)
│   ├── Monitoring vs observability; known-unknowns vs unknown-unknowns
│   ├── Telemetry signals: metrics, logs, traces, events, profiles (continuous profiling), RUM/synthetics
│   ├── Metrics: types (counter, gauge, histogram, summary), cardinality, resolution, aggregation, percentiles (p50/p95/p99) & averages' lies, rates, saturation [PERF]
│   ├── Logs: structured (JSON) vs unstructured, levels, correlation/request IDs, sampling, retention, PII hygiene, log pipelines
│   ├── Traces: spans, context propagation (W3C traceparent), sampling (head/tail), service maps, exemplars
│   ├── Frameworks: Four Golden Signals (latency, traffic, errors, saturation), RED (Rate/Errors/Duration), USE (Utilization/Saturation/Errors) [PERF]
│   ├── SLI/SLO/SLA, error budgets, burn-rate alerting (multi-window), service tiers
│   ├── Alerting principles: symptom-based vs cause-based, actionable, owner & runbook per alert, severity, deduplication, alert fatigue, paging vs ticketing
│   ├── Dashboards: audience-based design, RED/USE per service, drill-down paths, avoiding vanity metrics
│   └── OpenTelemetry: SDKs/auto-instrumentation, Collector (receivers/processors/exporters), OTLP, semantic conventions
│
├── 2. OPEN-SOURCE STACK (I → A)
│   ├── Prometheus: pull model, scrape configs, service discovery, exporters (node, blackbox, cAdvisor), PromQL (rate, increase, histogram_quantile, aggregation, by/without, offset, recording rules), Alertmanager (routing, inhibition, silences), federation/remote write, Thanos/Mimir (overview)
│   ├── Grafana: data sources, dashboards, variables, alerting, Explore, annotations
│   ├── Logs: Loki (LogQL), ELK/OpenSearch, Fluent Bit/Fluentd/Vector pipelines
│   ├── Traces: Tempo/Jaeger/Zipkin
│   ├── Uptime/synthetic: blackbox exporter, Uptime Kuma (self-hosted), k6 checks
│   └── Local lab: Docker Compose observability stack (Prometheus + Grafana + Loki + Tempo + sample app)
│
├── 3. AWS OBSERVABILITY (B → A) [AWS]
│   ├── CloudWatch Metrics: namespaces, dimensions, resolution (standard 1 min / high-res), statistics & percentiles, metric math, retention, custom metrics (PutMetricData, Embedded Metric Format), metric streams
│   ├── CloudWatch Alarms: metric/composite/anomaly-detection, evaluation periods & datapoints-to-alarm, missing-data treatment, actions (SNS, Auto Scaling, EC2 actions, Systems Manager OpsItems), alarm states
│   ├── CloudWatch Logs: log groups/streams, retention, metric filters, subscription filters (Lambda/Kinesis/Firehose), Logs Insights query language (fields, filter, stats, sort, parse, dedup, bin), Live Tail, log classes & cost, cross-account observability, data protection
│   ├── Agents & collection: CloudWatch agent (memory/disk/procstat/logs), ADOT collector, Container Insights, Lambda Insights, Application Signals (SLOs/service maps), RUM, Synthetics canaries, Network Monitor
│   ├── Tracing: X-Ray (traces, segments, subsegments, sampling, service map, groups), ServiceLens
│   ├── Audit & config: CloudTrail (management/data/Insights events, trails vs event history, CloudTrail Lake queries, integrity validation), AWS Config (recorder, rules, conformance packs, timeline/relationships), VPC Flow Logs, ALB/NLB/CloudFront/WAF/Route 53 logs, S3 access logs
│   ├── Health & ops: AWS Health Dashboard (personal vs service), Trusted Advisor, Compute Optimizer, DevOps Guru, Systems Manager (Session Manager, Run Command, Automation runbooks, Parameter Store, OpsCenter, Explorer), Resilience Hub, Fault Injection Service
│   ├── Managed open source: Amazon Managed Service for Prometheus, Amazon Managed Grafana, OpenSearch Service
│   └── Query practice: Logs Insights recipes (top errors, p99 latency by route, requests per status, slowest Lambda invocations, 5xx by target), CloudTrail Lake recipes (who changed what), Athena over S3 logs/flow logs
│
├── 4. AZURE OBSERVABILITY (B → A) [AZ]
│   ├── Azure Monitor core: metrics database (platform metrics, custom metrics), Logs (Log Analytics workspaces, tables, retention/archive, commitment tiers), Activity Log, Diagnostic settings (route to workspace/storage/Event Hub), data collection rules (DCR), Azure Monitor Agent
│   ├── KQL (Kusto Query Language): where, project, extend, summarize (count/avg/percentile/bin), join, union, render, parse, mv-expand, let, time filters, common tables (AzureActivity, AzureDiagnostics/resource-specific tables, Heartbeat, Perf, InsightsMetrics, ContainerLogV2, AppRequests, AppExceptions, AppTraces, AppDependencies, SigninLogs, AuditLogs)
│   ├── Alerts: metric alerts (static/dynamic thresholds), log search alerts, activity log alerts, smart detection, alert processing rules, action groups (email/SMS/webhook/Logic App/Function/ITSM), alert states, severity
│   ├── Application Insights: SDK/auto-instrumentation (OpenTelemetry distro), Application Map, transaction search/end-to-end transaction, failures/performance blades, live metrics, availability tests (standard/multi-step retired → Playwright-based [verify]), profiler/snapshot debugger, sampling, workspace-based resource
│   ├── Insights solutions: VM Insights (+ dependency map), Container Insights, Network Insights, Storage Insights, Key Vault insights, SQL Insights
│   ├── Health: Resource Health, Service Health (planned maintenance/health advisories), Azure Advisor, Defender for Cloud recommendations
│   ├── Networking diagnostics: Network Watcher (topology, IP flow verify, next hop, connection troubleshoot, packet capture, NSG/VNet flow logs & Traffic Analytics, connection monitor)
│   ├── Visualization & automation: Workbooks, dashboards, Managed Grafana, Managed Prometheus, Logic Apps/Functions automation, Azure Automation runbooks, Azure Chaos Studio, Azure Resource Graph
│   └── Query practice: KQL recipes (failed requests by operation, dependency latency, VM CPU/memory outliers, activity log "who changed X", container restarts, Sign-in failures)
│
├── 5. INCIDENT RESPONSE LIFECYCLE (B → A)
│   ├── Phases: preparation → detection → triage → declaration → mitigation → resolution → recovery → review/learning
│   ├── Severity & priority definitions (SEV1–SEV4), impact vs urgency, customer impact assessment, when to declare an incident
│   ├── Roles: Incident Commander, Ops/Tech Lead, Communications Lead, Scribe, Subject-Matter Experts; command structure; avoiding hero culture
│   ├── First 15 minutes checklist: verify the alert, scope blast radius, check recent changes, check dependency/provider status pages (AWS Health/Azure Service Health), choose mitigation, open comms channel/war room, assign roles
│   ├── Mitigation before root cause: rollback, feature flag off, scale up, failover, traffic shift, rate limit, shed load, disable non-critical features, restart (with care), block bad traffic
│   ├── Communication: internal updates cadence, stakeholder/status page messaging templates, customer-facing language, escalation paths, handoffs between shifts
│   ├── Decision-making under pressure: hypothesis list, time-boxing, one change at a time, recording decisions & timestamps, avoiding blame, knowing when to escalate
│   ├── Evidence preservation: logs/metrics snapshots, pcaps, heap/thread dumps, config & deploy history, screenshots
│   ├── Resolution & recovery: verifying health via SLIs, monitoring after fix, backfilling/cleaning data, closing incident
│   └── Special incident types: security incidents (credential leak, crypto-mining, data exposure), data loss/corruption, cloud provider outage/region impairment, DDoS, cost-spike incidents, certificate expiry, DNS incidents
│
├── 6. ON-CALL & OPERATIONS PRACTICE (I → A)
│   ├── On-call design: rotations, follow-the-sun, escalation policies, paging tools (PagerDuty, Opsgenie/Jira Service Management, Grafana OnCall, Azure Monitor action groups + SMS) [verify free-tier availability], sustainable load, compensation/culture
│   ├── Runbooks/playbooks: structure (symptom, impact, checks, commands, mitigation, escalation, validation), keeping them executable & tested, automation of runbooks (SSM Automation, Azure Automation, Logic Apps), ChatOps
│   ├── Change management: change windows, deploy freezes, risk assessment, change logs correlated to incidents
│   ├── Toil reduction, automation, self-healing patterns, auto-remediation guardrails
│   ├── Capacity & reliability reviews, game days, disaster recovery drills, chaos engineering (steady state, hypothesis, blast radius; AWS FIS, Azure Chaos Studio, Chaos Mesh/Litmus)
│   ├── Tooling: status pages, incident channels, timeline builders, Jira/Linear, incident bots
│   └── Metrics: MTTD, MTTA, MTTR (and its pitfalls), MTBF, incident frequency/severity trends, SLO attainment
│
├── 7. POSTMORTEMS & LEARNING (B → A)
│   ├── Blameless culture; just culture; local rationality; hindsight bias
│   ├── Postmortem template: summary, impact (duration/users/revenue), timeline (UTC), detection, response, root cause & contributing factors, what went well/poorly/lucky, action items (owner/priority/due), lessons, follow-up review
│   ├── Causal analysis methods: 5 Whys (limits), fishbone, fault tree, STAMP/CAST (overview), change-timeline correlation
│   ├── Action item quality: preventive vs detective vs mitigative; tracking to closure
│   ├── Sharing knowledge: internal write-ups, incident review meetings, public postmortem reading list (AWS/Azure/GitHub/Cloudflare/GitLab etc.)
│   └── Building YOUR postmortem portfolio from lab incidents (repo /postmortems)
│
├── 8. SYSTEMATIC TROUBLESHOOTING METHOD (B → A)
│   ├── Core loop: define the problem (what/when/where/who/how much) → gather evidence → form hypotheses → test least-cost-first → change one thing → verify → document → prevent
│   ├── "What changed?" discipline: deploys, config, infra, dependencies, certificates, quotas, traffic patterns, time/date, data growth
│   ├── Scoping: all users vs some, one region/AZ vs all, one version/instance vs fleet, always vs intermittent, since when
│   ├── Strategies: divide & conquer/bisect the request path, compare working vs failing, reproduce in staging, bypass layers (curl direct to origin), shift traffic, differential diagnosis
│   ├── Layered mental model: DNS → edge/CDN/WAF → LB → network policy → compute → runtime/app → cache → DB → downstream APIs → identity/permissions → quotas/limits → cloud provider health (link to module 01 flow)
│   ├── Tools by layer (cheat sheet to build): dig/curl/openssl, LB/WAF logs, flow logs, `ss`/`tcpdump`, top/vmstat/iostat, app logs/traces, slow query logs, CloudTrail/Activity Log, K8s describe/events
│   ├── Cognitive pitfalls: confirmation bias, anchoring, "it must be the network", fixing symptoms, tunnel vision, shotgun debugging
│   ├── Performance troubleshooting: latency breakdown, saturation hunting, tail latency, queueing analysis, USE method walk-through, retry amplification detection [PERF]
│   ├── Failure patterns catalog: thundering herd, cache stampede, retry storm, cascading failure, resource exhaustion (fds, ports, connections, threads, disk, inodes, memory), slow dependency, bad deploy, config drift, expired credentials/certs, clock skew, quota limits, noisy neighbor, DNS TTL failover lag, split brain, hot partitions, queue backlog, memory leaks, GC pauses, deadlocks
│   └── Interview-style scenario practice: "site is slow", "5xx spike", "can't SSH", "bill spiked", "login failing", "data missing"
│
└── 9. SRE & RELIABILITY CULTURE (I → A)
    ├── SRE principles: SLOs drive priorities, error budgets, toil limits, blameless learning, automation
    ├── Production readiness reviews, launch checklists, dependency risk analysis, graceful degradation design
    ├── Incident metrics & reliability reporting for leadership
    └── Reading list: Google SRE Book & Workbook (free online), Release It!, AWS Builders' Library, Azure Well-Architected Reliability, Incident Response (PagerDuty open docs)
```

## 2. LEVELED TABLE

| Level | Topics |
|---|---|
| (B) | Signals (metrics/logs/traces), golden signals, CloudWatch/Azure Monitor basics, simple alarms, incident lifecycle & severity, blameless postmortem template |
| (I) | Logs Insights/KQL queries, PromQL, dashboards, alert design, SLO/SLI, Application Insights/X-Ray, runbooks, on-call, systematic troubleshooting, change correlation |
| (A) | Burn-rate alerts, OpenTelemetry pipelines, tail-latency analysis, chaos/game days, complex multi-service RCA, incident command, failure-pattern recognition |

## 3. AWS ↔ AZURE MAPPING

| Concept | AWS | Azure |
|---|---|---|
| Metrics & alarms | CloudWatch Metrics/Alarms | Azure Monitor Metrics/Alerts |
| Log store & query | CloudWatch Logs + Logs Insights | Log Analytics + KQL |
| APM / tracing | X-Ray / Application Signals | Application Insights |
| Control-plane audit | CloudTrail | Activity Log (+ Entra logs) |
| Config compliance/history | AWS Config | Azure Policy + Resource Graph + Change Analysis |
| Provider health | AWS Health Dashboard | Service Health / Resource Health |
| Network diagnostics | Reachability Analyzer, Flow Logs | Network Watcher |
| Synthetic checks | CloudWatch Synthetics | App Insights availability tests |
| Ops automation | Systems Manager Automation | Azure Automation / Logic Apps |
| Chaos engineering | Fault Injection Service | Chaos Studio |
| Managed Prometheus/Grafana | AMP / AMG | Azure Managed Prometheus / Managed Grafana |
| Alert notification | SNS / Chatbot | Action Groups |

## 4. LABS (FREE LOCAL + FREE-TIER-SAFE)

- [ ] L14.1 Local observability stack with Docker Compose; instrument a sample app (metrics, JSON logs, traces via OpenTelemetry)
- [ ] L14.2 Write 25 PromQL queries and 25 Logs Insights/KQL queries; save to /cheatsheets
- [ ] L14.3 Define an SLO (e.g., 99.9% availability, p95 < 300 ms) with error budget and multi-window burn-rate alerts
- [ ] L14.4 CloudWatch: custom metric + alarm + SNS email; composite alarm; anomaly detection demo
- [ ] L14.5 Enable CloudTrail event history analysis: "who changed this security group?" in under 2 minutes
- [ ] L14.6 X-Ray/ADOT tracing on a Lambda/API Gateway or EC2 app; analyze service map
- [ ] L14.7 Azure: Log Analytics + KQL (sandbox/student), Application Insights on a sample app, Network Watcher IP flow verify
- [ ] L14.8 Game day: inject failure (kill instance, fill disk, block port, slow dependency), detect with alerts, mitigate, write postmortem
- [ ] L14.9 Tabletop exercise with Claude: role-play incident commander over 5 scenarios; practice comms messages
- [ ] L14.10 Read 10 public postmortems; summarize patterns in your notes

## 5. TROUBLESHOOTING DRILLS (METHOD-FIRST)

- [ ] Alert says "5xx spike": run the full first-15-minutes checklist and document
- [ ] Latency rises only at p99: find tail cause (GC, noisy neighbor, retries, DB lock)
- [ ] Alerts firing constantly: tune thresholds, add SLO-based alerting
- [ ] No data on the dashboard: diagnose agent/permissions/network/retention issue
- [ ] Post-deploy regression: use change correlation to isolate in < 10 minutes
- [ ] Cloud provider degradation: distinguish own bug vs provider issue with Health dashboards
- [ ] Logging cost explosion: find the chatty source and fix

## 6. CAPSTONE / DONE WHEN

- [ ] Run 5 full simulated incidents end-to-end (detect → mitigate → RCA → postmortem) with timelines and runbooks stored in the repo
- [ ] Present a monitoring/alerting/on-call design for a sample 3-tier + serverless system on AWS and Azure
- [ ] Explain golden signals, SLOs/error budgets, and blameless postmortems fluently in interviews
- [ ] Build a personal "troubleshooting playbook" (layers × tools × common causes)

## 7. OFFICIAL / FREE SOURCES

Google SRE Book & Workbook (sre.google) · AWS Builders' Library · AWS Observability Best Practices guide · CloudWatch/X-Ray/CloudTrail docs · Azure Monitor / Application Insights docs · Kusto Query Language reference · Prometheus & Grafana docs · OpenTelemetry docs · PagerDuty Incident Response docs (open) · Atlassian Incident Handbook · Brendan Gregg (USE method) · Public postmortem collections (e.g., danluu/post-mortems on GitHub)
