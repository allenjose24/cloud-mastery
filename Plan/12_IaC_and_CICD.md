# 12 — INFRASTRUCTURE AS CODE & CI/CD (TERRAFORM/OPENTOFU, CLOUDFORMATION, BICEP, GITHUB ACTIONS, AZURE DEVOPS)

> **Teaching contract (for ANY Claude session given this file):**
> This file lists WHAT to learn, not the explanations. Teach one leaf at a time, in file order, Basic → Intermediate → Advanced.
> For each leaf: plain-English concept + why it exists + analogy → exact verified code/config → line-by-line breakdown → Reference Pattern section where values reference other values → tie-back → key takeaway → ⚠ NOTE → comparison tables.
> Comma-separated items on one line are separate leaf topics. Verify tool versions, provider arguments, and backend features (e.g., S3 state locking options) against current docs; never invent arguments. Gap-check and add missing topics. Summary table + confirmation after each section.
> Levels: (B) (I) (A). Cloud tags: [AWS] [AZ] [BOTH]. Core tags: [DM] (DAGs/state machines) [SE] [SEC].
> Reference Patterns to always include: variable/local/output/module output references; resource attribute references; data source references; for_each/count indexing; remote state references; CloudFormation !Ref/!GetAtt/!Sub; Bicep symbolic names; GitHub Actions contexts/expressions.

---

## 1. MINDMAP

```
IaC & CI/CD
│
├── 1. IaC FUNDAMENTALS (B)
│   ├── Why IaC: repeatability, review, versioning, drift prevention, disaster recovery, speed
│   ├── Declarative vs imperative; idempotency; desired state vs actual state; reconciliation [SE]
│   ├── Immutable vs mutable infrastructure; cattle vs pets; golden images vs config management
│   ├── State, drift, plan/preview, change sets; blast radius; environments & workspaces
│   ├── Dependency graphs (DAG) and ordering; cycles [DM]
│   ├── IaC tool landscape: Terraform/OpenTofu, CloudFormation, CDK, Bicep/ARM, Pulumi, Crossplane, Ansible, Packer
│   └── GitOps concept: Git as source of truth, pull-based reconciliation
│
├── 2. TERRAFORM / OPENTOFU (B → A) [BOTH]
│   ├── Workflow: init, fmt, validate, plan (-out), apply, destroy, show, output, state commands, console, graph
│   ├── HCL syntax: blocks, arguments, expressions, types (string/number/bool/list/set/map/object/tuple), type constraints, null handling
│   ├── Core objects: terraform block (required_version, required_providers), provider (config, alias, auth), resource, data source, variable (type, default, validation, sensitive, nullable), local, output (sensitive), module
│   ├── Expressions & functions: interpolation, conditionals, for expressions, splat, dynamic blocks, string/collection/numeric/encoding/filesystem/network (cidrsubnet, cidrhost) functions, templatefile
│   ├── Meta-arguments: count vs for_each (trade-offs, keys vs index), depends_on, provider, lifecycle (create_before_destroy, prevent_destroy, ignore_changes, replace_triggered_by, preconditions/postconditions)
│   ├── Modules: structure (main/variables/outputs/versions), registry modules, versioning, composition, input/output design, module sources (git, registry, local), avoiding "mega-modules"
│   ├── State: purpose, local vs remote backends (S3 with locking [DynamoDB lock vs native lockfile — verify current], azurerm backend with blob lease, Terraform Cloud/HCP), encryption, state file contents (secrets!), state surgery (mv, rm, import, replace), import blocks, moved blocks, removed blocks, drift detection (plan -refresh-only)
│   ├── Workspaces vs directory-per-environment vs Terragrunt-style layouts
│   ├── Providers: AWS (aws), Azure (azurerm, azapi), authentication methods (env vars, profiles, OIDC, managed identity), provider versions & lock file, default_tags
│   ├── Testing & quality: terraform validate, tflint, `terraform test`, Terratest (overview), policy as code (OPA/Conftest, Sentinel overview, Checkov, Trivy config scanning), cost estimation (Infracost)
│   ├── OpenTofu vs Terraform: fork history, licensing, compatibility, registry differences, state encryption (OpenTofu feature) [verify current]
│   ├── Safe operations: plan review, targeted apply caveats, apply from CI only, locking, partial failure recovery, rollbacks via git revert + apply
│   └── Advanced: for_each over maps of objects, dynamic schemas, multi-region/multi-account providers, cross-stack data (remote state vs data sources vs parameter store), large-scale refactors, provisioners (why to avoid), terraform-docs, pre-commit
│
├── 3. AWS-NATIVE IaC (B → A) [AWS]
│   ├── CloudFormation: template anatomy (AWSTemplateFormatVersion, Parameters, Mappings, Conditions, Resources, Outputs, Rules, Transform), intrinsic functions (!Ref, !GetAtt, !Sub, !Join, !Select, !FindInMap, !If, Fn::ImportValue), pseudo parameters, DependsOn, DeletionPolicy/UpdateReplacePolicy, stacks, change sets, drift detection, rollback behavior (UPDATE_ROLLBACK_FAILED, ROLLBACK_COMPLETE), nested stacks, StackSets, custom resources, resource import, stack policies, service roles
│   ├── AWS CDK: constructs (L1/L2/L3), apps/stacks, synth, bootstrap, context, aspects, testing assertions, CDK Pipelines
│   ├── AWS SAM (serverless transforms), Service Catalog (overview)
│   └── Comparison: CloudFormation vs Terraform (state management, drift, speed, multi-cloud, DSL)
│
├── 4. AZURE-NATIVE IaC (B → A) [AZ]
│   ├── ARM templates (JSON): schema, parameters, variables, resources, outputs, dependsOn, copy loops, deployment modes (incremental vs complete), scopes (RG/sub/MG/tenant), linked/nested templates
│   ├── Bicep: syntax, symbolic names, parameters (decorators), variables, resources, modules, loops/conditions, existing resources, outputs, scopes, what-if, linter, decompile/convert, Azure Verified Modules, Bicep registry
│   ├── Deployments: az deployment group/sub/mg/tenant create, what-if, deployment stacks (lifecycle/unmanage/deny settings), template specs, parameter files (.bicepparam)
│   ├── Azure Developer CLI (azd) overview; Azure Resource Graph for drift/inventory; Azure Policy (DeployIfNotExists) as guardrails
│   └── Comparison: Bicep vs ARM vs Terraform azurerm/azapi
│
├── 5. CONFIGURATION MANAGEMENT & IMAGE BUILDING (I → A)
│   ├── Ansible: inventory (static/dynamic: aws_ec2, azure_rm), ad-hoc, playbooks, tasks, handlers, variables & facts, templates (Jinja2), roles, collections, idempotency, check/diff mode, vault, tags, delegation, error handling, connection (SSH/WinRM/SSM)
│   ├── Packer: builders (amazon-ebs, azure-arm), provisioners, post-processors, HCL templates, image pipelines (EC2 Image Builder / Azure Image Builder)
│   ├── cloud-init for first boot; Systems Manager State Manager / Azure Automanage / Machine Configuration
│   └── Pets-to-cattle migration strategy; patching via image rebuild vs in-place
│
├── 6. CI/CD FUNDAMENTALS (B → I)
│   ├── Continuous Integration, Continuous Delivery vs Deployment; pipeline stages: lint → build → unit test → security scans → package → publish artifact → deploy → verify → promote
│   ├── Pipelines as DAGs; triggers (push, PR, schedule, manual, webhook); runners/agents (hosted vs self-hosted); caching; artifacts; matrix builds; concurrency control [DM]
│   ├── Environments & promotion (dev → staging → prod), approvals, change windows, protected branches, required checks
│   ├── Secrets management in pipelines; OIDC federation (no long-lived keys) to AWS/Azure [SEC]; least-privilege deploy roles; supply-chain security (pin actions by SHA, dependency review, provenance, SBOM, signing) [SEC]
│   ├── Testing pyramid; static analysis (SAST), dependency scanning (SCA), container scanning, IaC scanning, DAST overview; quality gates
│   ├── Versioning & releases: semantic versioning, changelogs, tags, release notes, artifact registries (ECR/ACR, GHCR, package registries)
│   └── DORA metrics: deployment frequency, lead time, change failure rate, MTTR
│
├── 7. GITHUB ACTIONS (B → A) [BOTH]
│   ├── Workflow YAML anatomy: on (events + filters), jobs, needs, runs-on, steps, uses vs run, env, with, outputs, if conditions
│   ├── Contexts & expressions: github, env, vars, secrets, job, steps, runner, needs, matrix; functions (contains, hashFiles, success, failure, always, fromJSON)
│   ├── Reusable workflows (workflow_call), composite actions, custom actions (JS/Docker), matrix strategies, concurrency groups, caching (actions/cache), artifacts, service containers
│   ├── Environments, deployment protection rules, required reviewers, environment secrets/variables
│   ├── OIDC: id-token permission, aws-actions/configure-aws-credentials, azure/login (federated credentials), trust conditions on repo/branch/environment [SEC]
│   ├── Security hardening: GITHUB_TOKEN permissions (least privilege), pin actions to SHA, avoid pull_request_target pitfalls, secret handling, self-hosted runner risks, Dependabot for actions
│   ├── Self-hosted runners (EC2/VM/AKS actions-runner-controller), ephemeral runners, costs & free minutes limits [verify current]
│   └── Debugging: re-run with debug logging, act (local), step summaries, annotations
│
├── 8. AZURE DEVOPS & OTHER CI/CD (I) [AZ]
│   ├── Azure DevOps: Boards, Repos, Pipelines (YAML: stages/jobs/steps/templates/variables/variable groups/environments/approvals/checks), service connections (workload identity federation), agents (Microsoft-hosted vs self-hosted), Artifacts, Test Plans, free-tier parallelism availability [verify]
│   ├── AWS CodeBuild/CodePipeline/CodeDeploy (overview); GitLab CI, Jenkins (concepts, Jenkinsfile), CircleCI (awareness)
│   └── Choosing CI/CD tooling; migration between systems
│
├── 9. DEPLOYMENT STRATEGIES & RELEASE ENGINEERING (I → A)
│   ├── Recreate, rolling, blue/green, canary, A/B, shadow/dark launch, feature flags, immutable deployments, rollbacks & roll-forward
│   ├── Platform implementations: ASG instance refresh, ALB weighted target groups, CodeDeploy, Lambda aliases, App Service slots, AKS/EKS rolling updates, Argo Rollouts/Flagger (overview)
│   ├── Database migrations in pipelines: expand/contract, backward compatibility, migration tooling (Flyway/Liquibase/Alembic)
│   ├── Pre/post-deploy verification: smoke tests, synthetic checks, SLO-based promotion, automated rollback triggers
│   └── Change management & release communication
│
├── 10. GITOPS & PLATFORM ENGINEERING (A)
│   ├── Argo CD / Flux (pull-based deployment), app-of-apps, drift correction, secrets (SOPS, External Secrets, sealed-secrets overview)
│   ├── Atlantis/Terraform Cloud-style PR automation for IaC; policy gates
│   └── Internal developer platforms, golden paths, templates (overview)
│
└── 11. IaC & CI/CD TROUBLESHOOTING (I → A)
    ├── Terraform: state lock stuck (force-unlock safely), provider auth errors (expired SSO/OIDC/token, wrong subscription/region), "resource already exists" (import), drift & unexpected diffs (computed values, ignore_changes), dependency cycles, count/for_each unknown values at plan, partial apply & recovery, destroy failures (dependent resources, non-empty buckets, ENIs lingering), provider version upgrade breaks, API rate limiting, quota errors, eventual consistency errors, sensitive values in logs/state
    ├── CloudFormation: ROLLBACK_COMPLETE, UPDATE_ROLLBACK_FAILED (continue rollback), resource limit/name conflicts, IAM capabilities required, circular dependency, custom resource hangs (no response → 1 hr timeout), stack drift, delete failed (non-empty S3, dependencies)
    ├── Bicep/ARM: validation vs deployment failures, InvalidTemplate, ResourceNotFound ordering, provider not registered, policy denials (RequestDisallowedByPolicy), quota/SKU availability, what-if mismatches, deployment name collisions, complete-mode deletions
    ├── CI/CD: flaky tests, cache poisoning/staleness, secrets missing in forked PRs, permissions errors (GITHUB_TOKEN/OIDC subject mismatch), runner out of disk/memory, timeouts, artifact retention, concurrency collisions, matrix explosions, YAML syntax/indentation & expression pitfalls, version drift of actions
    ├── Deployment failures: health checks fail after deploy, config drift between environments, DB migration failure mid-deploy, partial rollouts, rollback not possible (irreversible migration), image tag latest ambiguity
    └── Incident link: "what changed?" — correlate deploys/IaC applies with incidents (change logs, CloudTrail/Activity Log)
```

## 2. LEVELED TABLE

| Level | Topics |
|---|---|
| (B) | IaC concepts, Terraform workflow & resources/variables/outputs, CloudFormation/Bicep basics, GitHub Actions basics, CI vs CD |
| (I) | Modules, remote state & locking, for_each/count, CFN change sets/Bicep modules, Ansible basics, OIDC federation, approvals/environments, deployment strategies |
| (A) | State surgery, large-scale module design, policy as code, drift automation, CDK, deployment stacks, GitOps, supply-chain security, multi-account pipelines |

## 3. AWS ↔ AZURE ↔ NEUTRAL MAPPING

| Concept | AWS | Azure | Neutral |
|---|---|---|---|
| Native IaC | CloudFormation / CDK | ARM / Bicep | Terraform / OpenTofu, Pulumi |
| Preview changes | Change sets | what-if | terraform plan |
| Multi-env at scale | StackSets | Deployment stacks / MG deployments | Workspaces/Terragrunt |
| Image build | EC2 Image Builder | Azure Image Builder | Packer |
| CI/CD (native) | CodeBuild/CodePipeline/CodeDeploy | Azure Pipelines/DevOps | GitHub Actions, GitLab CI, Jenkins |
| Pipeline-to-cloud auth | IAM role via OIDC | Workload identity federation | OIDC |
| Artifact/image registry | ECR / CodeArtifact | ACR / Azure Artifacts | GHCR |
| Config mgmt | SSM State Manager | Machine Configuration | Ansible |

## 4. LABS (FREE-TIER-SAFE)

- [ ] L12.1 Terraform: deploy S3 bucket + IAM role; use variables/outputs/locals; inspect state file; destroy
- [ ] L12.2 Build a VPC module (CIDR via cidrsubnet, for_each subnets, tags); publish to your repo; consume in two environments
- [ ] L12.3 Remote state: S3 backend + locking; create a lock conflict; recover; demonstrate import/moved/removed blocks
- [ ] L12.4 Terraform: EC2 + ALB + ASG 3-tier stack; add tflint, Checkov, `terraform test`, Infracost-style cost review
- [ ] L12.5 CloudFormation: same bucket/role stack; change set; trigger rollback intentionally; drift detection
- [ ] L12.6 Bicep: RG-scope deployment, module, what-if; azurerm equivalent in Terraform (sandbox/student)
- [ ] L12.7 GitHub Actions: lint/test/build container → OIDC to AWS → deploy; add environment approval; reusable workflow
- [ ] L12.8 Azure DevOps/Actions OIDC to Azure; deploy Bicep
- [ ] L12.9 Blue/green or canary deploy with ALB weighted target groups; automated rollback on failed health check
- [ ] L12.10 Ansible playbook configuring nginx on two lab hosts (idempotency proven by second run)

## 5. TROUBLESHOOTING DRILLS

- [ ] State lock stuck; corrupted/lost state recovery from S3 versioning
- [ ] Out-of-band console change → drift; reconcile by import or revert
- [ ] Dependency cycle & "known after apply" for_each errors
- [ ] Partial apply left half the infra — recover cleanly
- [ ] CFN stack stuck in UPDATE_ROLLBACK_FAILED
- [ ] Pipeline can't assume role (OIDC subject mismatch)
- [ ] Bad deploy → measure time to rollback; improve
- [ ] Secrets leaked in pipeline logs/state — remediate

## 6. CAPSTONE / DONE WHEN

- [ ] Entire lab environment reproducible from one repo and one pipeline run (AWS), with PR plan comments, policy checks, OIDC auth, drift detection schedule, and teardown pipeline
- [ ] Equivalent Azure Bicep/Terraform deployment (real or what-if) documented
- [ ] Explain Terraform state, locking, drift and import, plus CloudFormation rollback behavior, in an interview

## 7. OFFICIAL SOURCES

Terraform/OpenTofu docs & provider docs (aws, azurerm) · HashiCorp Developer tutorials · AWS CloudFormation User Guide · AWS CDK Developer Guide · Bicep documentation (learn.microsoft.com) · Azure Verified Modules · GitHub Actions docs & security hardening guide · Azure DevOps docs · Ansible docs · Packer docs · DORA research · "Terraform: Up & Running" (book, not free) · OWASP CI/CD security risks
