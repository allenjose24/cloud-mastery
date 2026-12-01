# 10 — DATABASES & CACHING (FUNDAMENTALS → RDS/AURORA/DYNAMODB ↔ AZURE SQL/COSMOS DB)

> **Teaching contract (for ANY Claude session given this file):**
> This file lists WHAT to learn, not the explanations. Teach one leaf at a time, in file order, Basic → Intermediate → Advanced.
> For each leaf: plain-English concept + why it exists + analogy → exact verified SQL/CLI/IaC → line-by-line breakdown → tie-back → key takeaway → ⚠ NOTE → AWS ↔ Azure comparison table.
> Comma-separated items on one line are separate leaf topics. Verify engine versions, SKUs, limits, and service names against current docs; never invent. Gap-check and add missing topics. Summary table + confirmation after each section.
> Levels: (B) (I) (A). Cloud tags: [AWS] [AZ] [BOTH]. Core tags: [DBMS] [DS/ALGO] [OS] [CN] [SEC] [PERF].
> Focus: operate and troubleshoot databases as a cloud engineer (availability, connectivity, performance, backup/restore), not become a DBA-only specialist.

---

## 1. MINDMAP

```
DATABASES & CACHING
│
├── 1. DATABASE FUNDAMENTALS (B → I) [DBMS]
│   ├── Data models: relational, key-value, document, wide-column, graph, time-series, search, in-memory, ledger
│   ├── Relational essentials: tables, keys, relationships, normalization (1NF–3NF/BCNF), denormalization trade-offs
│   ├── SQL fluency: DDL/DML/DQL, joins, aggregates, subqueries/CTEs, window functions, views, stored procedures, triggers
│   ├── Indexes: B-tree, hash, covering, composite (column order), partial; index cost; EXPLAIN / query plans; sequential scan vs index scan [DS/ALGO]
│   ├── Transactions: ACID, isolation levels (read committed, repeatable read, serializable), anomalies (dirty/non-repeatable/phantom), MVCC, locks, deadlocks
│   ├── Storage engine concepts: WAL/redo log, checkpoints, buffer pool, page structure, vacuum/autovacuum (Postgres), InnoDB (MySQL), fsync/durability trade-offs [OS]
│   ├── Replication: physical vs logical, sync vs async, primary/replica, lag, failover, split-brain, quorum
│   ├── Scaling: vertical, read replicas, partitioning (declarative), sharding strategies (range/hash/directory), connection pooling (PgBouncer, ProxySQL, RDS Proxy)
│   ├── Distributed data theory: CAP, PACELC, consistency models (strong, eventual, causal, bounded staleness), consensus (Raft/Paxos overview) [DS/ALGO]
│   ├── NoSQL data modeling: access-pattern-first design, partition key design, hot keys, denormalization, single-table design
│   ├── Caching: cache-aside, read/write-through, write-behind, TTL/eviction (LRU/LFU), stampede/dogpile, invalidation, Redis data structures & persistence (RDB/AOF), clustering, Memcached differences [PERF]
│   ├── Backup concepts: logical vs physical, full/incremental/PITR (WAL/binlog), RPO/RTO, restore testing, retention
│   └── Security basics: least privilege DB roles, encryption at rest/in transit, secret rotation, SQL injection awareness, auditing [SEC]
│
├── 2. AWS RELATIONAL: RDS & AURORA (B → A) [AWS]
│   ├── RDS engines (PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, Db2) — what AWS manages vs you manage (shared responsibility)
│   ├── Instance classes (db.m/r/t), storage types (gp3, io1/io2, magnetic), storage autoscaling, IOPS provisioning, burstable credit behavior
│   ├── Networking: DB subnet groups, VPC placement, public accessibility flag, security groups (port 5432/3306/1433), endpoints (DNS names), IAM DB authentication, RDS Proxy
│   ├── Availability: Multi-AZ instance deployment (sync standby, DNS failover), Multi-AZ DB cluster (readable standbys), failover behavior & timing, maintenance windows, auto minor version upgrade, blue/green deployments
│   ├── Read scaling: read replicas (async, cross-region, promotion), replica lag metrics
│   ├── Config: parameter groups (static vs dynamic, reboot required), option groups, engine versions & extended support
│   ├── Backups: automated backups (retention, PITR), manual snapshots, copy/share snapshots, restore creates new instance (new endpoint!), AWS Backup integration, deletion protection, final snapshot
│   ├── Monitoring: CloudWatch metrics (CPU, FreeableMemory, FreeStorageSpace, DatabaseConnections, ReadIOPS/WriteIOPS, ReplicaLag, BurstBalance/EBSIOBalance), Enhanced Monitoring, Performance Insights (DB load, wait events, top SQL), logs export (slow query, error logs)
│   ├── Security: KMS encryption (at creation), SSL/TLS (rds-ca bundles, CA rotation), secrets rotation with Secrets Manager, audit logging
│   ├── Aurora (MySQL/PostgreSQL compatible): cluster architecture (shared distributed storage across 3 AZs, 6 copies), writer/reader endpoints, custom endpoints, up to 15 replicas, failover priorities, Aurora Serverless v2 (ACUs), Global Database (cross-region), Backtrack (MySQL), cloning, parallel query (overview), I/O-Optimized vs Standard
│   └── Migration: DMS, SCT, native tools (pg_dump/restore, mysqldump), logical replication, cutover planning
│
├── 3. AWS NoSQL, CACHE & OTHER (B → A) [AWS]
│   ├── DynamoDB: tables, items, attributes, primary key (partition + sort), data types, capacity modes (on-demand vs provisioned + autoscaling), RCU/WCU math, consistency (eventual vs strong reads), GSI vs LSI, query vs scan, pagination, conditional writes, transactions, TTL, Streams, DAX, global tables, backups/PITR, export/import S3, throttling (ProvisionedThroughputExceeded), hot partitions & adaptive capacity, item size limit, single-table design, PartiQL
│   ├── ElastiCache: Redis/Valkey (replication groups, cluster mode, Multi-AZ, failover, snapshots) and Memcached; parameter groups, subnet groups, encryption in transit/at rest, AUTH/RBAC, eviction policies, memory metrics
│   ├── MemoryDB (durable Redis-compatible), DocumentDB (Mongo-compatible), Neptune (graph), Keyspaces (Cassandra), Timestream (time series), QLDB (retired; ledger concept) [verify], OpenSearch Service (search/log analytics), Redshift (warehouse overview), Athena/Glue (query over S3)
│   └── Decision guide: relational vs DynamoDB vs cache vs search vs analytics
│
├── 4. AZURE DATABASES (B → A) [AZ]
│   ├── Azure SQL family: Azure SQL Database (single DB, elastic pools, purchasing models DTU vs vCore, serverless auto-pause, Hyperscale, service tiers), SQL Managed Instance, SQL Server on Azure VMs; logical server, firewall rules, private endpoints, Entra authentication, TDE, Always Encrypted, auditing, Defender for SQL
│   ├── Availability & DR: zone redundancy, active geo-replication, auto-failover groups (listener endpoints), PITR, long-term retention, geo-restore, maintenance windows
│   ├── Azure Database for PostgreSQL / MySQL (Flexible Server): compute tiers, HA (zone-redundant/same-zone), read replicas, private access (VNet integration) vs public access, server parameters, extensions, backups/PITR, maintenance, connection pooling (built-in PgBouncer), migration service
│   ├── Cosmos DB: resource model (account/database/container/item), APIs (NoSQL, MongoDB, Cassandra, Gremlin, Table, PostgreSQL), partition keys & logical/physical partitions, RU/s (manual, autoscale, serverless), five consistency levels (strong, bounded staleness, session, consistent prefix, eventual), multi-region writes, change feed, TTL, indexing policy, throttling 429 & retry-after, backup modes
│   ├── Azure Cache for Redis / Azure Managed Redis: tiers, clustering, geo-replication, persistence, networking (private link, VNet), TLS, eviction; migration notes on retirement timelines [verify current]
│   ├── Data platform overview: Synapse/Fabric, Data Factory, Databricks (awareness only), Azure AI Search, Data Explorer (Kusto)
│   └── Migration: Azure Database Migration Service, Azure Migrate, native tools
│
├── 5. DATABASE OPERATIONS & SRE (I → A)
│   ├── Capacity & performance: connection limits (max_connections vs memory), pool sizing, slow query analysis, lock contention, bloat/vacuum, replication lag, IOPS/throughput ceilings, noisy queries, parameter tuning basics, plan regressions
│   ├── HA/DR strategy: RPO/RTO per tier, failover testing (RDS reboot with failover / Azure planned failover), connection retry logic, DNS TTL & client caching, read-after-write consistency with replicas
│   ├── Backup/restore drills: PITR to new instance, validation, cross-region restore, schema migration safety (expand/contract), online schema changes
│   ├── Secrets & access: rotating credentials without downtime, IAM/Entra auth tokens, least-privileged app roles, network isolation (private subnets/endpoints)
│   ├── Observability: golden signals for DB (latency, traffic/QPS, errors, saturation), dashboards & alerts (CPU > x, free storage, connections, replica lag, deadlocks), slow log shipping
│   ├── Cost: right-sizing, reserved capacity, storage growth, snapshots retention, serverless vs provisioned, DynamoDB/Cosmos capacity modes
│   └── Migration & upgrade playbooks: major version upgrades, blue/green, rollback plans, downtime windows
│
├── 6. LOCAL PRACTICE STACK (B → I)
│   ├── Run Postgres/MySQL/Redis/MongoDB in Docker; pgAdmin/DBeaver/psql/mysql clients; sample datasets
│   ├── DynamoDB Local, Azure Cosmos DB emulator (Windows/Docker) [verify availability], LocalStack options
│   └── Load generation: pgbench, sysbench, redis-benchmark; simulate failures (kill primary, fill disk, exhaust connections)
│
└── 7. DATABASE TROUBLESHOOTING (I → A)
    ├── Can't connect: DNS/endpoint, SG/NSG/firewall (port, source), subnet/route, public accessibility, SSL required/CA mismatch, auth failure (password/IAM token/Entra), max connections, wrong port/db name, private endpoint DNS
    ├── Slow: missing index, N+1 queries, plan change, lock waits, connection storm, CPU credit exhaustion, IOPS limit, replica lag causing stale reads, cold cache after failover/restore (lazy-load), noisy neighbor, unbounded scans
    ├── Failover issues: app doesn't reconnect (DNS caching/pool), long failover time, long-running transactions, split connections, read-only errors after failover
    ├── Storage full / autoscaling blocked / WAL growth due to replication slot (Postgres) / binlog retention
    ├── Replica lag causes: large transactions, write bursts, underpowered replica, long queries on replica, network
    ├── Backup/restore pitfalls: restore creates new endpoint, parameter group not copied, SG/subnet group choices, restore time at scale, encrypted snapshot cross-account/region key access
    ├── DynamoDB/Cosmos throttling: hot partition/key, burst capacity, wrong key design, scan misuse, autoscale lag, retries with jitter
    ├── Parameter changes needing reboot; maintenance window surprises; extended support costs
    └── Security incidents: exposed DB (0.0.0.0/0), leaked credentials, SQL injection, excessive privileges
```

## 2. LEVELED TABLE

| Level | Topics |
|---|---|
| (B) | SQL basics, ACID, indexes, RDS/Azure SQL creation, SGs/firewall, backups, Redis cache basics, DynamoDB/Cosmos concepts |
| (I) | Multi-AZ/HA, read replicas, PITR, parameter groups, Performance Insights, RDS Proxy, partition key design, capacity modes, failover groups |
| (A) | Aurora architecture, global DB/geo-replication, isolation/locking, replication lag analysis, consistency trade-offs, hot partitions, major-version upgrades |

## 3. AWS ↔ AZURE MAPPING

| Concept | AWS | Azure |
|---|---|---|
| Managed relational (SQL Server/Oracle/OSS) | RDS | Azure SQL Database / MI; PostgreSQL & MySQL Flexible Server |
| Cloud-native relational | Aurora | Azure SQL Hyperscale / Cosmos DB for PostgreSQL (varies) |
| Key-value/document NoSQL | DynamoDB | Cosmos DB (NoSQL API) / Table |
| Mongo-compatible | DocumentDB | Cosmos DB for MongoDB |
| In-memory cache | ElastiCache / MemoryDB | Azure Cache for Redis / Azure Managed Redis |
| Connection pooling | RDS Proxy | Built-in pooling (PgBouncer) / app-level |
| HA | Multi-AZ | Zone-redundant HA / failover groups |
| Read scaling | Read replicas | Read replicas / readable secondaries |
| PITR | Automated backups | PITR + LTR |
| DB monitoring | Performance Insights | Query Performance Insight / Query Store / Insights |
| Migration | DMS/SCT | DMS/Azure Migrate |

## 4. LABS (FREE-TIER-SAFE; DELETE DBs AND SNAPSHOTS AFTER)

- [ ] L10.1 Run Postgres + Redis locally; practice joins, indexes, EXPLAIN ANALYZE, transactions & locks (two sessions), deadlock reproduction
- [ ] L10.2 Create an RDS instance (smallest free-eligible) in private subnets; connect through a bastion/SSM; test SG rules; enable Performance Insights & logs
- [ ] L10.3 Take snapshot; PITR restore into new instance; compare endpoints/params; cleanup
- [ ] L10.4 Multi-AZ failover test (reboot with failover): measure downtime; fix app reconnection logic
- [ ] L10.5 DynamoDB: design table for an access pattern list; GSI; capacity modes; force throttling and implement backoff
- [ ] L10.6 ElastiCache or local Redis: cache-aside demo; measure hit rate; stampede simulation
- [ ] L10.7 Azure (sandbox/student): Azure SQL serverless + firewall + private endpoint (if allowed); Cosmos DB RU/s, partition key experiment
- [ ] L10.8 Run pgbench to saturate connections/CPU; observe metrics and tune pool/params

## 5. TROUBLESHOOTING DRILLS

- [ ] App times out to DB (SG vs NACL vs route vs DNS vs endpoint) — isolate with `nc`, `psql`, `dig`
- [ ] "Too many connections" — pool leak vs spike; fix with pooling/proxy
- [ ] Slow query after deploy — find via Performance Insights / slow log; add index; verify plan
- [ ] Storage full on RDS/Postgres due to WAL/replication slot
- [ ] Replica lag causing stale reads
- [ ] Failover leaves app hung (DNS cache, pool not recycling)
- [ ] DynamoDB hot key throttling; Cosmos 429s
- [ ] Restored instance has wrong SG/parameters/ endpoint

## 6. CAPSTONE / DONE WHEN

- [ ] Operate a primary + replica + cache + backup strategy for a sample app, with documented RPO/RTO, failover test results, and runbooks
- [ ] Diagnose 8 unseen database incidents using metrics/logs/queries only
- [ ] Explain Multi-AZ vs read replica, Aurora vs RDS, Cosmos consistency levels, and DynamoDB partitioning to an interviewer

## 7. OFFICIAL SOURCES

Amazon RDS & Aurora User Guides · DynamoDB Developer Guide · ElastiCache docs · AWS Database Blog · Azure SQL docs · Azure Database for PostgreSQL/MySQL docs · Cosmos DB docs · Azure Cache for Redis/Managed Redis docs · PostgreSQL & MySQL official docs · Use The Index, Luke (free) · Designing Data-Intensive Applications (book, not free) · Redis docs
