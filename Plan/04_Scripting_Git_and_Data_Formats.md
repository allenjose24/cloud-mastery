# 04 — SCRIPTING, GIT & DATA FORMATS (AUTOMATION LITERACY)

> **Teaching contract (for ANY Claude session given this file):**
> This file lists WHAT to learn, not the explanations. Teach one leaf at a time, in file order, Basic → Intermediate → Advanced.
> For each leaf: plain-English concept + why it exists + analogy → exact verified code/command → line-by-line / flag-by-flag breakdown → tie-back → key takeaway → ⚠ NOTE → comparison tables.
> Comma-separated items on one line are separate leaf topics. Verify version-sensitive facts (SDK versions, CLI flags); never invent. Gap-check and add missing topics. Summary table + confirmation after each section.
> Levels: (B) (I) (A). Core tags: [OS] [CN] [DBMS] [DS/ALGO] [SE] [DM] [SEC] [PERF].

---

## 1. MINDMAP

```
SCRIPTING, GIT & DATA FORMATS
│
├── 1. BASH FOR OPERATIONS (B → A)
│   ├── Script anatomy: shebang, permissions, PATH, arguments ($0 $1 $@ $#), exit codes
│   ├── Variables, quoting rules (single/double/none), parameter expansion (${var:-default}, ${var#prefix}, ${var//a/b}), arrays, associative arrays
│   ├── Control flow: if/elif, [[ ]] vs [ ], case, for, while, until, break/continue, functions, local vars, return codes
│   ├── Input/output: read, here-docs, redirection, process substitution, mktemp, tee
│   ├── Robustness: set -euo pipefail, trap (EXIT/ERR/INT), idempotent scripts, lock files, retries with backoff, timeouts, logging functions
│   ├── Argument parsing: getopts, usage text, validation
│   ├── Text & data tooling: grep/sed/awk/cut/jq/yq pipelines, xargs -P (parallelism), find -exec
│   ├── Quality: shellcheck, shfmt, bats testing (A), POSIX sh vs bash differences
│   └── Cloud ops script patterns: loop over regions/accounts, tag-based cleanup, orphan finder, bulk start/stop, log fetch
│
├── 2. PYTHON FOR CLOUD (B → A)
│   ├── Setup: python3, venv, pip, requirements.txt/pyproject, pipx, uv (optional), type hints
│   ├── Language essentials: types, lists/dicts/sets/tuples, comprehensions, functions, *args/**kwargs, classes, modules, packages, context managers, generators, exceptions, f-strings, pathlib, datetime/timezones
│   ├── Working with data: json, yaml (PyYAML/ruamel), csv, regex (re) [DM], argparse/typer/click, logging, os/sys/subprocess, requests/httpx
│   ├── AWS SDK (boto3): sessions/profiles, clients vs resources, paginators, waiters, error handling (ClientError codes), retries & config, STS assume-role, S3/EC2/IAM/CloudWatch examples
│   ├── Azure SDK for Python: azure-identity (DefaultAzureCredential, managed identity), azure-mgmt-* (compute, network, resource), azure-storage-blob
│   ├── Reliability patterns: retries with exponential backoff + jitter, timeouts, idempotency, rate limit handling, pagination loops [DS/ALGO]
│   ├── Concurrency basics: threads vs processes vs asyncio, concurrent.futures for parallel API calls [OS] [PERF]
│   ├── Testing & quality: pytest, mocking cloud calls (moto for AWS; mocks for Azure SDK), ruff/black, pre-commit, docstrings
│   ├── Packaging & deployment: scripts → CLI tools, Lambda/Azure Functions packaging, Docker images
│   └── Cloud tooling scripts: inventory generator, cost reporter, unused-resource finder, tag auditor, log summarizer, health checker
│
├── 3. POWERSHELL (B → I) (needed for Azure/Windows)
│   ├── Cmdlets (Verb-Noun), objects & pipeline, Get-Help, Get-Member, Select/Where/ForEach-Object, formatting, providers
│   ├── Variables, scripting constructs, functions, modules, error handling (try/catch, -ErrorAction)
│   ├── Az PowerShell module: Connect-AzAccount, Get-AzResource, New-AzVM etc.; AWS Tools for PowerShell (overview)
│   └── Remoting: WinRM/PSRemoting, SSH remoting; execution policy
│
├── 4. CLIs & QUERYING (B → I)
│   ├── AWS CLI v2: configure, profiles, SSO, --region, --output (json/table/text), --query (JMESPath), --filter, pagination (--no-paginate, --max-items), --dry-run, waiters, aws help, CLI auto-prompt, aliases
│   ├── Azure CLI: az login (flows), az account, az group/vm/network/storage/aks, --query (JMESPath), -o table/tsv/json, az config, az interactive, az rest
│   ├── JMESPath practice set; jq (select, map, group_by, @csv, --arg), yq
│   ├── Direct REST: curl with SigV4 (awscurl) / bearer tokens (az account get-access-token) [SEC]
│   └── CloudShell: AWS CloudShell, Azure Cloud Shell (free, browser-based; limits)
│
├── 5. DATA FORMATS (B → I)
│   ├── JSON (syntax, schema, pitfalls), YAML (indentation, anchors/aliases, multi-doc, gotchas: Norway problem, tabs), TOML, INI, XML (overview), CSV/TSV, HCL syntax
│   ├── JSON Schema, OpenAPI/Swagger (read & test APIs), Protobuf (overview), Base64/URL encoding, UUIDs, timestamps (ISO 8601/UTC/epoch)
│   └── Templating: Jinja2, Go templates, envsubst, Helm templating preview
│
├── 6. GIT & GITHUB (B → A)
│   ├── Mental model: working tree, staging area, commits, DAG [DM] [DS/ALGO], HEAD, refs, remotes
│   ├── Core commands: init, clone, status, add -p, commit, diff, log (graph/oneline), show, restore, reset (soft/mixed/hard), revert, checkout/switch, branch, merge, rebase (interactive), cherry-pick, stash, tag, fetch/pull/push, remote
│   ├── Conflict resolution, reflog recovery, bisect, blame, worktrees (A), submodules (overview), sparse checkout
│   ├── Branching strategies: trunk-based, GitFlow, GitHub Flow, release branches; semantic versioning; conventional commits
│   ├── Collaboration: forks, pull requests, code review practices, CODEOWNERS, branch protection, required checks, signed commits (GPG/SSH/sigstore) [SEC]
│   ├── Hygiene: .gitignore, .gitattributes, Git LFS (overview), large file avoidance, secret scanning (gitleaks, trufflehog, GitHub push protection), removing leaked secrets (rotate first!)
│   ├── Hooks: pre-commit framework, commit-msg hooks
│   ├── GitHub features: Issues/Projects, Actions (preview → module 12), Pages (host your notes), Codespaces, Dependabot, Security tab
│   └── Azure Repos (overview) and parity concepts
│
├── 7. APIs & WEB BASICS FOR OPS (B → I)
│   ├── REST principles, resources/verbs/status codes, idempotency, pagination, filtering, rate limits, versioning
│   ├── Authentication: API keys, Basic, Bearer/JWT, OAuth2 flows, HMAC/SigV4 signing [SEC]
│   ├── Tools: curl, httpie, Postman/Bruno, jq pipelines, webhooks testing (ngrok-like tunnels)
│   └── Reading API docs; error handling; retries; SDK vs CLI vs REST decision
│
├── 8. DOCUMENTATION & DIAGRAMS AS CODE (B → I)
│   ├── Markdown fluency, tables, code fences, Mermaid (flowchart, sequence, ER, state, C4-ish), PlantUML (overview)
│   ├── Architecture decision records (ADR), runbooks, READMEs, postmortem templates
│   └── Static sites for notes: GitHub Pages, MkDocs (optional)
│
├── 9. BUILD & TASK AUTOMATION (I)
│   ├── Makefile / just / taskfile; environment management (direnv, .env handling, never commit secrets)
│   └── Reproducible dev environments: devcontainers, Codespaces, WSL provisioning scripts
│
└── 10. CS FOR INFRA ENGINEERS (I) [DS/ALGO] [DM]
    ├── Hash maps, queues, stacks, heaps, trees, graphs; complexity (Big-O)
    ├── Graph/DAG thinking: dependency ordering (Terraform graph, CI pipelines), topological sort, cycle detection
    ├── Regex & finite automata intuition; parsing logs
    └── Concurrency hazards: race conditions, deadlocks, idempotent retries
```

## 2. LEVELED TABLE

| Level | Topics |
|---|---|
| (B) | Bash basics, Python basics, JSON/YAML, Git basics, aws/az CLI basics, Markdown, Mermaid |
| (I) | Robust Bash, boto3/Azure SDK, JMESPath/jq, rebasing/conflicts, branching strategies, REST/OAuth, pytest/moto, PowerShell/Az |
| (A) | Concurrency/backoff design, bats/shell testing, reflog/bisect mastery, signing/secrets workflows, packaging tools, asyncio |

## 3. LABS (FREE, LOCAL)

- [ ] L4.1 Write `cloud-env-check.sh` (versions + identity check) with set -euo pipefail, trap, logging
- [ ] L4.2 Write a Bash orphan-finder for the AWS CLI (unattached EBS, unassociated EIPs, idle LBs) with `--query`
- [ ] L4.3 Python: tag auditor with boto3 paginators; add retries/backoff; unit-test with moto
- [ ] L4.4 Python: Azure resource inventory with DefaultAzureCredential
- [ ] L4.5 PowerShell: list/stop/start lab VMs with Az module
- [ ] L4.6 Git kata: create conflicts, resolve, rebase interactively, recover a lost commit via reflog, bisect a planted bug
- [ ] L4.7 Add gitleaks pre-commit hook; commit a fake key and watch it block; practice the "leaked secret" response
- [ ] L4.8 Write 20 JMESPath and 20 jq one-liners against sample cloud JSON

## 4. TROUBLESHOOTING DRILLS

- [ ] Script works interactively, fails in cron/CI (env/PATH/quoting)
- [ ] YAML indentation/type bugs (Norway problem, tabs)
- [ ] API pagination bug returning partial lists
- [ ] Retry storm: backoff without jitter
- [ ] Wrong profile/region/account used by CLI; guard with identity checks
- [ ] Merge conflict in lock files; force-push mistakes and recovery
- [ ] Credentials leaked in git history — rotate, purge, verify

## 5. CAPSTONE / DONE WHEN

- [ ] Ship a small ops CLI in Python (inventory + cleanup, dry-run default, JSON/table output, tests, README)
- [ ] Automate nightly teardown of tagged lab resources across AWS and Azure
- [ ] Explain Git internals (blobs/trees/commits) and recover from 5 broken-repo scenarios

## 6. OFFICIAL / FREE SOURCES

GNU Bash manual · ShellCheck wiki · Python.org tutorial & docs · Boto3 docs · Azure SDK for Python docs · PowerShell docs (learn.microsoft.com) · AWS CLI & Azure CLI references · Pro Git book (free) · GitHub Docs · jq manual · JMESPath tutorial · Mermaid docs
