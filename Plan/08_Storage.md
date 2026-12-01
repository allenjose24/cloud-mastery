# 08 — CLOUD STORAGE (BLOCK, FILE, OBJECT, BACKUP, MIGRATION)

> **Teaching contract (for ANY Claude session given this file):**
> This file lists WHAT to learn, not the explanations. Teach one leaf at a time, in file order, Basic → Intermediate → Advanced.
> For each leaf: plain-English concept + why it exists + analogy → exact verified CLI/IaC/policy → flag-by-flag breakdown → tie-back → key takeaway → ⚠ NOTE → AWS ↔ Azure comparison table.
> Comma-separated items on one line are separate leaf topics. Verify storage classes, tiers, limits, and pricing details against current docs; never invent. Gap-check and add missing topics. Summary table + confirmation after each section.
> Levels: (B) (I) (A). Cloud tags: [AWS] [AZ] [BOTH]. Core tags: [OS] [DBMS] [DS/ALGO] [SEC] [PERF].

---

## 1. MINDMAP

```
CLOUD STORAGE
│
├── 1. STORAGE FUNDAMENTALS (B)
│   ├── Block vs file vs object: access method, protocol, latency, scale, typical use
│   ├── Metrics: capacity, IOPS, throughput, latency, queue depth, durability vs availability (nines) [PERF]
│   ├── Redundancy: replication, erasure coding, RAID concepts, failure domains (disk, rack, AZ, region) [DS/ALGO]
│   ├── Consistency models (strong vs eventual) and their effect on apps [DBMS]
│   ├── Replication ≠ backup; snapshots vs backups vs archives; RPO/RTO relationship
│   ├── Data classification, retention, legal hold, lifecycle thinking
│   └── Storage under the hood (preview): network-attached block, distributed object stores, metadata services
│
├── 2. AWS OBJECT STORAGE: S3 (B → A) [AWS]
│   ├── Core: buckets (global namespace, regional), objects (key, value, metadata, tags), prefixes/"folders", size limits, ETags, URLs (path vs virtual-hosted)
│   ├── Consistency: strong read-after-write; listing semantics; request rate scaling per prefix [PERF]
│   ├── Storage classes: Standard, Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier Instant/Flexible Retrieval/Deep Archive, Express One Zone; min durations, retrieval fees, retrieval times
│   ├── Lifecycle rules (transition/expire/abort multipart/noncurrent versions), Intelligent-Tiering config, Storage Lens, Inventory, Analytics
│   ├── Versioning, delete markers, MFA delete, Object Lock (governance/compliance, legal hold), replication (CRR/SRR, RTC, delete marker replication, existing objects via batch)
│   ├── Security: IAM vs bucket policy vs ACL (ownership controls; ACLs disabled by default), Block Public Access (account/bucket), access points, VPC endpoints & endpoint policies, presigned URLs, CORS, encryption (SSE-S3, SSE-KMS with bucket keys, SSE-C, DSSE-KMS, client-side), TLS enforcement, Access Analyzer for S3, Macie [SEC]
│   ├── Data movement: multipart upload, transfer acceleration, Batch Operations, S3 Sync (CLI), s3api vs s3 CLI differences, DataSync, Snow family, Transfer Family
│   ├── Events & integration: event notifications → SNS/SQS/Lambda/EventBridge; Select/Athena querying; static website hosting + CloudFront OAC
│   ├── Logging: server access logs vs CloudTrail data events; metrics in CloudWatch
│   └── Pitfalls: public exposure, request cost surprises, small-object overhead, lifecycle min-size charges, versioning cost growth, cross-region transfer costs
│
├── 3. AWS BLOCK & FILE: EBS, INSTANCE STORE, EFS, FSx (B → A) [AWS]
│   ├── EBS volume types: gp3 (baseline/iops/throughput provisioned separately), gp2 (burst credits), io1/io2 (Block Express), st1/sc1 (HDD), magnetic legacy; sizing rules; IOPS/throughput math [PERF]
│   ├── EBS features: snapshots (incremental, stored in S3-managed), fast snapshot restore, Data Lifecycle Manager, encryption by default (KMS), Multi-Attach, Elastic Volumes (modify live), RAID on EBS
│   ├── Instance store: ephemeral NVMe; data loss scenarios
│   ├── EFS: NFSv4, performance modes, throughput modes (elastic/provisioned/bursting), storage classes, mount targets per AZ, access points, security groups, encryption, backups
│   ├── FSx family overview: Windows File Server, Lustre, NetApp ONTAP, OpenZFS
│   └── AWS Backup: plans, vaults, vault lock, cross-region/account copies, restore testing
│
├── 4. AZURE STORAGE (B → A) [AZ]
│   ├── Storage account: kinds/performance tiers (Standard/Premium), redundancy (LRS, ZRS, GRS, GZRS, RA-GRS, RA-GZRS), naming, endpoints, account-level settings
│   ├── Blob storage: block/append/page blobs, containers, access tiers (hot/cool/cold/archive), rehydration, lifecycle management, versioning, soft delete (blob/container), change feed, point-in-time restore, immutability policies (WORM), object replication, static website, hierarchical namespace (ADLS Gen2), SFTP, NFS 3.0 on blob
│   ├── Auth & security: Entra ID RBAC (data-plane roles: Storage Blob Data Reader/Contributor), shared key (disable it), SAS (account/service/user-delegation; stored access policies), storage firewall (selected networks, IP rules), private endpoints vs service endpoints, encryption at rest (Microsoft-managed vs customer-managed keys, infrastructure encryption), TLS min version, secure transfer, Defender for Storage [SEC]
│   ├── Azure Files: SMB/NFS shares, tiers (premium/transaction optimized/hot/cool), Azure File Sync, snapshots, identity-based auth (AD DS/Entra Kerberos)
│   ├── Managed Disks: types (Standard HDD, Standard SSD, Premium SSD, Premium SSD v2, Ultra), sizing/IOPS caps, bursting, shared disks, snapshots/incremental, disk encryption (SSE-PMK/CMK, ADE, confidential), disk reservation
│   ├── Queue & Table storage (overview), Data Lake Storage Gen2 (analytics basis)
│   ├── Azure NetApp Files (overview), Elastic SAN (overview)
│   ├── Tools: AzCopy, Storage Explorer, az storage CLI (auth modes: login vs key vs SAS), Data Box family
│   └── Azure Backup (vaults, policies, soft delete), Azure Site Recovery (DR replication), Backup center
│
├── 5. DESIGN & OPERATIONS (I → A)
│   ├── Choosing storage: workload → type decision tree (OS disk, DB, shared files, static assets, logs, archives, data lake)
│   ├── Performance tuning: IO size, queue depth, striping, caching (host caching in Azure disks, EBS-optimized), throughput limits at VM level
│   ├── Cost optimization: tiering, lifecycle, compression, deduplication, request/transaction costs, egress, small objects, snapshot sprawl
│   ├── Data protection strategy: versioning, snapshots, cross-region replication, immutable backups, ransomware resilience, restore testing [SEC]
│   ├── Migration & transfer: online (DataSync, AzCopy, Storage Mover), offline (Snowball, Data Box), network considerations, validating integrity (checksums)
│   ├── Monitoring: CloudWatch storage metrics / Azure Monitor storage metrics & logs, alerts on capacity/throttling/errors
│   └── Compliance: retention, encryption, residency, audit trails
│
├── 6. UNDER THE HOOD (A) [DS/ALGO] [DBMS]
│   ├── Object store architecture: front-end/auth → metadata/index → storage nodes; partitioning by key range/hash; hot partitions
│   ├── Erasure coding vs replication math; durability calculations; bit rot & scrubbing
│   ├── Azure Storage stream/partition layers; S3 consistency evolution (history)
│   └── Block storage over the network: volumes as replicated logs, snapshot mechanics (copy-on-write/redirect-on-write), lazy loading after restore ("first-touch" penalty)
│
└── 7. STORAGE TROUBLESHOOTING (I → A)
    ├── S3 403 AccessDenied: IAM, bucket policy, explicit deny, Block Public Access, object ownership/ACL, KMS key policy (kms:Decrypt), VPC endpoint policy, SCP, requester pays, wrong account/region; S3 404 NoSuchKey vs NoSuchBucket; 301 PermanentRedirect (region); 503 SlowDown; RequestTimeTooSkewed; SignatureDoesNotMatch; CORS preflight failures; incomplete multipart upload cost
│   ├── Azure: AuthorizationPermissionMismatch vs AuthenticationFailed (403), SAS expiry/clock skew/wrong permissions, storage firewall/private endpoint DNS, 409 conflicts/lease, 429/503 throttling, CORS, Key Vault CMK access loss, soft-delete confusion
    ├── Disk/volume: volume stuck attaching/detaching, device name mismatch (nvme), filesystem not grown after resize, mount failure on boot, wrong AZ for volume/instance, snapshot restore slow, IOPS throttling (VM-level vs volume-level), burst balance exhausted
    ├── File shares: NFS mount timeouts (SG/NSG, port 2049, DNS), SMB auth issues (port 445 blocked, Kerberos), throughput limits
    ├── Data loss/corruption: accidental delete (versioning/soft delete/restore), replication lag, backup restore failures
    └── Cost surprises: egress, request storms, versioned object accumulation, lifecycle misconfig
```

## 2. LEVELED TABLE

| Level | Topics |
|---|---|
| (B) | Block/file/object, S3 buckets/objects, storage classes, EBS basics, Blob/Files/Disks basics, versioning, presigned/SAS basics |
| (I) | Lifecycle, replication, encryption/KMS, bucket policies vs IAM, EBS types/IOPS, EFS, Azure redundancy options, firewall/private endpoints, backup |
| (A) | Object Lock/immutability, performance engineering, cross-account/tenant access patterns, durability math, restore strategies, data lake design |

## 3. AWS ↔ AZURE MAPPING

| Concept | AWS | Azure |
|---|---|---|
| Object storage | S3 | Blob Storage |
| Tiers | Standard/IA/Glacier… | Hot/Cool/Cold/Archive |
| Block volumes | EBS | Managed Disks |
| Ephemeral disk | Instance store | Temp disk / local NVMe |
| Shared files (NFS) | EFS | Azure Files NFS / Azure NetApp Files |
| Shared files (SMB) | FSx for Windows | Azure Files SMB |
| Time-limited access | Presigned URL | SAS token |
| Redundancy | Built-in multi-AZ (S3) / replication rules | LRS/ZRS/GRS/GZRS |
| Immutability | S3 Object Lock | Blob immutability policies |
| Bulk transfer | Snowball / DataSync | Data Box / AzCopy / Storage Mover |
| Backup | AWS Backup | Azure Backup |
| DR replication | Elastic Disaster Recovery | Azure Site Recovery |

## 4. LABS (FREE-TIER-SAFE)

- [ ] L8.1 S3: create bucket via CLI, upload with multipart, enable versioning, lifecycle, presigned URL; delete everything incl. versions
- [ ] L8.2 Host a static site on S3 + CloudFront (OAC); then break permissions on purpose and diagnose
- [ ] L8.3 Write a bucket policy that enforces TLS and VPC-endpoint-only access; test denial paths
- [ ] L8.4 SSE-KMS bucket: cross-account read requiring KMS key policy changes
- [ ] L8.5 EBS: attach, format, mount, snapshot, restore to another AZ, grow online; benchmark with fio (gp3 settings)
- [ ] L8.6 EFS mount from two instances; test permissions and throughput modes
- [ ] L8.7 Azure: storage account redundancy tour, blob tiers, lifecycle, SAS (user delegation), storage firewall + private endpoint (as sandbox permits); Azurite local emulator practice
- [ ] L8.8 Backup & restore drill: delete data, restore from versioning/soft delete/snapshots, record RPO/RTO

## 5. TROUBLESHOOTING DRILLS

- [ ] Same file readable by one user but 403 for another — trace each policy layer
- [ ] KMS-encrypted objects unreadable cross-account
- [ ] Presigned URL works then stops (expiry/role session expiry/clock skew)
- [ ] Filesystem still small after volume resize
- [ ] Throughput collapses on gp2 after burst; fix by gp3
- [ ] CORS error from a browser app to S3/Blob
- [ ] Azure storage firewall blocking an app that worked yesterday (IP change / private DNS)
- [ ] Surprise bill from versioned objects/incomplete multipart uploads/egress

## 6. CAPSTONE / DONE WHEN

- [ ] Design a storage architecture for a media app (hot, warm, archive, backup, DR) on AWS and Azure with cost estimates
- [ ] Recover from simulated accidental deletion and ransomware (immutable backup) with measured RPO/RTO
- [ ] Explain S3's and Azure Blob's consistency, durability, and replication in an interview setting

## 7. OFFICIAL SOURCES

Amazon S3 User Guide · Amazon EBS & EFS User Guides · AWS Backup docs · S3 Storage Lens docs · Azure Storage documentation (Blobs, Files, Disks) · Azure Backup/ASR docs · AzCopy docs · Azure Architecture Center (storage guides) · AWS & Microsoft "Well-Architected" storage guidance · Azure Storage "SOSP" paper (Windows Azure Storage) for architecture
