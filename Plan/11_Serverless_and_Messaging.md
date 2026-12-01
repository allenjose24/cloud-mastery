# 11 — SERVERLESS, EVENTS & MESSAGING (LAMBDA / API GATEWAY / SQS ↔ AZURE FUNCTIONS / SERVICE BUS)

> **Teaching contract (for ANY Claude session given this file):**
> This file lists WHAT to learn, not the explanations. Teach one leaf at a time, in file order, Basic → Intermediate → Advanced.
> For each leaf: plain-English concept + why it exists + analogy → exact verified code/CLI/IaC → line-by-line breakdown → tie-back → key takeaway → ⚠ NOTE → AWS ↔ Azure comparison table.
> Comma-separated items on one line are separate leaf topics. Verify runtimes, limits, hosting plans, and service names against current docs; never invent. Gap-check and add missing topics. Summary table + confirmation after each section.
> Levels: (B) (I) (A). Cloud tags: [AWS] [AZ] [BOTH]. Core tags: [OS] [CN] [DS/ALGO] [DM] [SE] [SEC] [PERF].

---

## 1. MINDMAP

```
SERVERLESS, EVENTS & MESSAGING
│
├── 1. SERVERLESS & EVENT-DRIVEN FUNDAMENTALS (B → I)
│   ├── Serverless definition: no server management, scale to zero, pay-per-use; FaaS vs BaaS vs serverless containers
│   ├── Event-driven architecture: events vs commands vs messages, producers/consumers, brokers, topics/queues/streams
│   ├── Delivery semantics: at-most-once, at-least-once, exactly-once (and why it's mostly an illusion), ordering guarantees, idempotency keys [DS/ALGO]
│   ├── Sync vs async invocation, request/response vs fire-and-forget, backpressure, load leveling
│   ├── Statelessness, externalized state, execution environment reuse, cold vs warm starts [OS]
│   ├── Patterns: fan-out/fan-in, pub/sub, work queue, competing consumers, saga (orchestration vs choreography), outbox, transactional messaging, circuit breaker, retry with exponential backoff + jitter, dead-letter queues, claim-check, strangler [SE]
│   ├── State machines & workflow orchestration concepts [DM]
│   └── Trade-offs: cost at scale, latency, vendor lock-in, debugging complexity, limits
│
├── 2. AWS LAMBDA (B → A) [AWS]
│   ├── Model: function, handler, event & context objects, runtimes (Python, Node.js, Java, .NET, Go, Ruby, custom/provided.al2023), architectures (x86/arm64), packaging (zip, container image up to 10 GB), layers, extensions
│   ├── Configuration: memory (CPU/network scale with memory), timeout (max 15 min), ephemeral storage (/tmp), environment variables (KMS), tags, concurrency, VPC config (ENIs/Hyperplane, NAT needs), file system (EFS), code signing
│   ├── Execution environment: init/invoke/shutdown phases, Firecracker microVM, reuse & global scope, cold start factors (runtime, package size, VPC, init code), mitigation (provisioned concurrency, SnapStart for Java/others, smaller packages) [OS]
│   ├── Invocation models: synchronous (API Gateway, ALB, SDK), asynchronous (S3, SNS, EventBridge; internal queue, retries ×2, destinations, DLQ, max event age), event source mappings/polling (SQS, Kinesis, DynamoDB Streams, MSK, MQ) with batching, batch window, partial batch responses, bisect on error, parallelization factor
│   ├── Concurrency: account limit, reserved concurrency (also a cap), provisioned concurrency, scaling rates, throttling (429 TooManyRequests), burst behavior, SQS event source scaling behavior
│   ├── Versions & aliases: $LATEST, immutable versions, weighted alias traffic shifting, CodeDeploy canary/linear; function URLs (auth types, CORS)
│   ├── Permissions: execution role vs resource-based policy (who can invoke), cross-account invoke, least privilege, PassRole
│   ├── Observability: CloudWatch Logs (log group per function, structured logs), metrics (Invocations, Errors, Duration, Throttles, ConcurrentExecutions, IteratorAge, DeadLetterErrors), X-Ray/ADOT, Lambda Insights, Powertools for AWS Lambda (logging/metrics/tracing/idempotency)
│   ├── Limits to know: payload sizes (6 MB sync/256 KB async), deployment package, timeout, concurrency, /tmp, response streaming
│   ├── Deployment & IaC: SAM, CDK, Terraform, Serverless Framework (overview), Lambda container images, CI/CD
│   └── Cost model: requests + GB-seconds, memory tuning (power tuning), arm64 savings, free tier allocation
│
├── 3. AWS API & INTEGRATION SERVICES (B → A) [AWS]
│   ├── API Gateway: REST vs HTTP vs WebSocket APIs, stages, deployments, resources/methods, integrations (Lambda proxy, HTTP, AWS service, mock, VPC link), authorizers (IAM, Cognito, Lambda authorizer, JWT), usage plans/API keys, throttling, caching, request/response mapping (VTL), CORS, custom domains + ACM, WAF, access logging, canary releases; 29 s timeout awareness
│   ├── ALB → Lambda target; AppSync (GraphQL) overview; Cognito (auth)
│   ├── SQS: standard vs FIFO, visibility timeout, long polling, DLQ + redrive, delay queues, message attributes, max message size, retention, batching, idempotent consumers, ordering & dedup (FIFO message groups), scaling consumers, queue depth metrics (ApproximateNumberOfMessagesVisible, AgeOfOldestMessage)
│   ├── SNS: topics, subscriptions (SQS, Lambda, HTTP, email, SMS), fan-out pattern, filter policies, FIFO topics, delivery retries/DLQ, message encryption
│   ├── EventBridge: event buses (default, custom, partner), rules & event patterns, targets, schedules/Scheduler, Pipes, archive & replay, schema registry, cross-account/region buses
│   ├── Step Functions: Amazon States Language (JSON), state types (Task, Choice, Parallel, Map, Wait, Pass, Succeed/Fail), Standard vs Express, service integrations (optimized/SDK), error handling (Retry, Catch), execution history, callbacks (task tokens), distributed map [DM]
│   ├── Streaming: Kinesis Data Streams (shards, partition keys, iterator age), Firehose (delivery), MSK (managed Kafka) overview, DynamoDB Streams
│   └── Others: Amazon MQ (RabbitMQ/ActiveMQ), AppFlow (overview), S3 event notifications
│
├── 4. AZURE FUNCTIONS & APP PLATFORM (B → A) [AZ]
│   ├── Functions model: function app, triggers & bindings (HTTP, Timer, Blob, Queue, Service Bus, Event Hubs, Event Grid, Cosmos DB), isolated worker vs in-process (retirement) [verify], runtimes (.NET, Node, Python, Java, PowerShell, custom handlers), host.json, local.settings.json, Core Tools
│   ├── Hosting plans: Consumption (legacy), Flex Consumption, Premium (pre-warmed), Dedicated (App Service plan), Container Apps hosting; scaling (scale controller), cold start, max timeouts per plan, networking (VNet integration, private endpoints) [verify current plan guidance]
│   ├── Durable Functions: orchestrator, activity, entity functions; patterns (function chaining, fan-out/fan-in, human interaction, monitor); Durable Task Scheduler [verify]
│   ├── Identity & security: managed identity, Key Vault references, function keys vs Entra auth (App Service Authentication/Easy Auth), IP restrictions
│   ├── Observability: Application Insights integration, live metrics, invocation traces, host logs, sampling
│   ├── App Service (PaaS web apps): plans/SKUs, deployment slots & swap, scaling, auth, custom domains/TLS, WebJobs, VNet integration, diagnostics ("Diagnose and solve problems")
│   ├── Logic Apps (workflow connectors; Consumption vs Standard), Power Automate (awareness only)
│   ├── Azure Container Apps (serverless containers: revisions, ingress, KEDA scaling, Dapr overview, jobs) → also in module 13
│   ├── Static Web Apps (front-end + managed functions)
│   └── API Management (APIM): gateway, products, policies (XML), subscriptions/keys, JWT validation, rate limiting, caching, backends, tiers (Consumption/Developer/Standard/Premium/v2), self-hosted gateway (overview) ↔ API Gateway
│
├── 5. AZURE MESSAGING & EVENTS (B → A) [AZ]
│   ├── Service Bus: namespaces (tiers), queues vs topics/subscriptions, rules/filters, sessions (FIFO), peek-lock vs receive-and-delete, lock duration & renewal, delivery count & dead-letter queue, duplicate detection, scheduled/deferred messages, transactions, auto-forward, partitioning, geo-DR
│   ├── Event Grid: system vs custom topics, event schemas (CloudEvents), subscriptions, filtering, retry/dead-letter, MQTT/namespace topics (overview)
│   ├── Event Hubs: partitions, consumer groups, checkpoints, capture, Kafka endpoint, throughput units/processing units
│   ├── Storage Queues (simple queues), Azure Web PubSub/SignalR (real-time awareness)
│   └── Decision guide: Service Bus vs Event Grid vs Event Hubs vs Storage Queue ↔ SQS/SNS/EventBridge/Kinesis
│
├── 6. DESIGN PRACTICES (I → A)
│   ├── Idempotent handlers; deduplication; poison message handling; retries & DLQ strategy; replay; ordering when needed
│   ├── Timeouts layered correctly (client < API gateway < function < downstream); avoid recursive invocation loops (S3 → Lambda → S3)
│   ├── Concurrency control: protecting downstream databases from function scale (reserved concurrency, RDS Proxy, queue buffering)
│   ├── Security: least privilege per function, secrets from vault, input validation, authorizers, private networking, event data sensitivity
│   ├── Cost control: runaway invocations, logging cost, API Gateway request costs, provisioned vs on-demand, budgets/alarms on invocation spikes
│   ├── Testing: local emulation (SAM local, Azure Functions Core Tools, LocalStack/Azurite), contract tests, event fixtures, load tests
│   └── Observability in distributed async flows: correlation IDs, trace propagation across queues, DLQ monitoring, age-of-oldest-message alarms
│
└── 7. SERVERLESS & MESSAGING TROUBLESHOOTING (I → A)
    ├── Lambda: timeouts (adjust memory/timeouts, downstream latency), out-of-memory (Max Memory Used), 429 throttles (account/reserved concurrency), AccessDenied (execution role vs resource policy), import/runtime errors (package/layers/arch mismatch), VPC function can't reach internet/AWS APIs (NAT/endpoints), cold-start latency, "Task timed out after X seconds", duplicate invocations (at-least-once), async failures vanishing (no DLQ/destination), SQS-trigger loops/poison messages & visibility timeout < function timeout, stuck Kinesis shard (iterator age), partial batch failures
    ├── API Gateway: 4xx vs 5xx (403 missing auth/WAF, 429 throttle, 502 malformed Lambda response, 504 integration timeout 29 s), CORS preflight, wrong stage/path/mapping, authorizer caching issues, custom domain/cert mismatch
    ├── Azure Functions: host not starting (storage connection / runtime mismatch), trigger not firing (connection, disabled, scale controller, network), cold start/timeouts per plan, binding/serialization errors, Key Vault reference failures, VNet integration DNS issues, durable orchestration replay constraints (non-deterministic code), poison messages in queues
    ├── Service Bus: lock lost/expired, message locked by another receiver, dead-lettering (MaxDeliveryCount, TTL expired), session handling issues, throttling by tier, connection/AMQP errors
    ├── Event Grid/EventBridge: events not delivered (filter mismatch, permissions/role on target, endpoint validation handshake), retries exhausted & dead-letter, schema mismatch
    └── Architecture-level: retry storms, thundering herd to DB, cascading failure through queues, unbounded backlog growth, cost spikes
```

## 2. LEVELED TABLE

| Level | Topics |
|---|---|
| (B) | Function basics, triggers, API Gateway/HTTP trigger, SQS/Queue basics, SNS/Event Grid pub-sub, logging basics, cold start concept |
| (I) | Event source mappings, DLQs/retries, aliases/slots, EventBridge/Service Bus features, Step Functions/Durable basics, VPC-attached functions, API auth |
| (A) | Concurrency/throttling strategy, idempotency & exactly-once reasoning, saga/outbox, Kafka-style streams (Kinesis/Event Hubs), partial batch responses, SnapStart/provisioned, orchestration design |

## 3. AWS ↔ AZURE MAPPING

| Concept | AWS | Azure |
|---|---|---|
| Functions | Lambda | Azure Functions |
| Orchestration | Step Functions | Durable Functions / Logic Apps |
| API front door | API Gateway | API Management / Functions HTTP / App Gateway |
| Queue | SQS | Service Bus queues / Storage Queues |
| Pub/sub | SNS | Service Bus topics / Event Grid |
| Event router | EventBridge | Event Grid |
| Stream ingest | Kinesis / MSK | Event Hubs |
| Serverless containers | Fargate / App Runner | Container Apps / ACI |
| PaaS web | Elastic Beanstalk / Amplify | App Service / Static Web Apps |
| Workflow connectors | AppFlow / Step Functions | Logic Apps |
| DLQ | SQS DLQ / destinations | Service Bus DLQ / Event Grid dead-letter |
| Tracing | X-Ray | Application Insights |

## 4. LABS (FREE-TIER-SAFE)

- [ ] L11.1 Lambda "hello" → API Gateway HTTP API → DynamoDB CRUD; logs and metrics; add auth (JWT/IAM)
- [ ] L11.2 S3 → Lambda image thumbnailer with DLQ; prove retries; avoid recursion
- [ ] L11.3 SQS standard + DLQ + Lambda consumer: poison message test, partial batch response, visibility timeout tuning
- [ ] L11.4 SNS → SQS fan-out with filter policies; EventBridge rule + scheduler
- [ ] L11.5 Step Functions: order workflow with Retry/Catch and a manual approval callback
- [ ] L11.6 Cold start experiment: memory sizes, arm64, package size, VPC; chart the results
- [ ] L11.7 Azure: HTTP-triggered function + Storage Queue trigger + Service Bus queue (DLQ test) using Core Tools locally and Azurite; deploy in sandbox/student sub if available
- [ ] L11.8 Build the same small event-driven app in AWS and Azure; write a comparison note

## 5. TROUBLESHOOTING DRILLS

- [ ] Lambda "Task timed out" — find slow downstream; fix timeout layering
- [ ] 429 throttling during burst; protect RDS with reserved concurrency/queue
- [ ] Duplicate processing — make handler idempotent
- [ ] Messages disappearing — async invoke without DLQ; add destinations
- [ ] API Gateway 502 from malformed Lambda response; 504 at 29 s
- [ ] VPC Lambda can't call external API — add NAT/endpoints
- [ ] Service Bus messages dead-lettered — read reason, fix, resubmit
- [ ] Function app won't start — storage account or app setting issue
- [ ] Recursive trigger cost explosion — detect and stop it (budget alarm)

## 6. CAPSTONE / DONE WHEN

- [ ] Ship an event-driven order-processing pipeline (API → queue → workers → DB → notifications) with DLQ, idempotency, tracing, alarms, and a runbook — on AWS and a conceptual/real Azure counterpart
- [ ] Explain delivery semantics, retries, and DLQs with concrete failure examples
- [ ] Diagnose 8 unseen serverless incidents from logs/metrics alone

## 7. OFFICIAL SOURCES

AWS Lambda Developer Guide · API Gateway, SQS, SNS, EventBridge, Step Functions docs · Serverless Land (patterns) · AWS Builders' Library (retries, timeouts, backoff) · Powertools for AWS Lambda · Azure Functions docs · Durable Functions docs · Service Bus / Event Grid / Event Hubs docs · API Management docs · Azure Architecture Center (event-driven & messaging patterns) · Enterprise Integration Patterns (concepts)
