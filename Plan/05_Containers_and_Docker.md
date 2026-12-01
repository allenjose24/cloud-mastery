# 05 — CONTAINERS & DOCKER (HOW "IT WORKS ON MY MACHINE" BECAME A STANDARD)

> **Teaching contract (for ANY Claude session given this file):**
> This file lists WHAT to learn, not the explanations. Teach one leaf at a time, in file order, Basic → Intermediate → Advanced.
> For each leaf: plain-English concept + why it exists + analogy → exact verified command/config → line-by-line / flag-by-flag breakdown → tie-back → key takeaway → ⚠ NOTE → comparison tables.
> Comma-separated items on one line are separate leaf topics. Verify version-sensitive facts (Docker/BuildKit flags, runtime versions); never invent. Gap-check and add missing topics. Summary table + confirmation after each section.
> Levels: (B) (I) (A). Core tags: [OS] [CN] [DBMS] [DS/ALGO] [SE] [DM] [SEC] [PERF].

---

## 1. MINDMAP

```
CONTAINERS & DOCKER
│
├── 1. WHY CONTAINERS (B)
│   ├── Problems solved: dependency hell, environment drift, density, fast startup, portability
│   ├── Containers vs VMs vs microVMs: isolation, performance, security, use cases [OS] [SEC]
│   ├── Immutable infrastructure & 12-factor apps [SE]: config in env, stateless processes, logs to stdout, disposability, port binding
│   └── Container ecosystem map: Docker, Podman, containerd, CRI-O, runc, OCI, Kubernetes, registries
│
├── 2. LINUX PRIMITIVES BEHIND CONTAINERS (I → A) [OS]
│   ├── Namespaces: pid, net, mnt, uts, ipc, user, cgroup (what each isolates)
│   ├── cgroups v1/v2: cpu (shares/quota), memory (limit/OOM), io, pids; how Docker --cpus/--memory map to cgroups
│   ├── Union/overlay filesystems: image layers, copy-on-write, overlay2, whiteouts
│   ├── chroot / pivot_root, capabilities (CAP_NET_ADMIN…), seccomp profiles, AppArmor/SELinux, no-new-privileges [SEC]
│   ├── Rootless containers & user namespaces
│   └── Build a "container from scratch" demo using unshare, chroot, cgroups
│
├── 3. OCI STANDARDS & RUNTIMES (I)
│   ├── OCI image spec (manifest, config, layers, digests), runtime spec, distribution spec
│   ├── High-level vs low-level runtimes: Docker Engine → containerd → runc (shim); CRI; CRI-O; Podman architecture
│   └── Image identity: tags vs digests, multi-arch manifests (amd64/arm64 → Graviton/Cobalt relevance)
│
├── 4. DOCKER BASICS (B)
│   ├── Architecture: client, daemon (dockerd), containerd, registry, contexts
│   ├── Lifecycle commands: pull, run, ps, stop/kill, start, rm, logs, exec, inspect, cp, stats, top, events, system df/prune
│   ├── docker run flags: -d, -it, --rm, --name, -p, -P, -v, --mount, -e, --env-file, --network, --restart, --user, --read-only, --cap-drop, --memory, --cpus, --health-cmd, --entrypoint
│   ├── Exit codes & signals: 0, 1, 125–127, 137 (SIGKILL/OOM), 139 (segfault), 143 (SIGTERM)
│   ├── PID 1 problem, signal handling, init (tini, --init), graceful shutdown
│   └── Debugging a running/crashed container: logs, exec, inspect, `docker run --rm -it image sh`, ephemeral debug containers
│
├── 5. IMAGES & DOCKERFILES (B → A)
│   ├── Dockerfile instructions: FROM, RUN, COPY, ADD, WORKDIR, ENV, ARG, EXPOSE, USER, ENTRYPOINT vs CMD (shell vs exec form), HEALTHCHECK, LABEL, VOLUME, STOPSIGNAL, SHELL
│   ├── Build cache mechanics, layer ordering, .dockerignore, BuildKit features (cache mounts, secrets mounts, ssh mounts, buildx, multi-platform builds)
│   ├── Multi-stage builds, build vs runtime images, distroless/slim/alpine trade-offs (musl vs glibc gotchas)
│   ├── Image size & speed optimization; reproducible builds; pinning versions/digests
│   ├── Tagging strategy (semver, git SHA, latest pitfalls), immutability
│   ├── Supply chain: SBOM (Syft), vulnerability scanning (Trivy/Grype/Docker Scout), signing (cosign/Notation), provenance (SLSA overview) [SEC]
│   └── Dockerfile linting (hadolint), best-practices checklist
│
├── 6. STORAGE IN CONTAINERS (I)
│   ├── Container writable layer vs volumes vs bind mounts vs tmpfs; volume drivers
│   ├── Data persistence patterns, backup/restore of volumes, permissions/UID mapping issues
│   └── Mapping to cloud: EBS/EFS/Azure Disk/Files with ECS/Kubernetes (preview for module 13)
│
├── 7. CONTAINER NETWORKING (I → A) [CN]
│   ├── Drivers: bridge (default & user-defined), host, none, overlay, macvlan
│   ├── Packet path: veth pairs, docker0/bridge, iptables NAT (MASQUERADE/DNAT for -p), conntrack
│   ├── Embedded DNS, service discovery by name, container-to-container vs host-to-container
│   ├── Port publishing, binding addresses (127.0.0.1 vs 0.0.0.0), firewall interactions (ufw bypass gotcha)
│   └── Troubleshooting: can't reach container, DNS resolution inside container, port conflicts
│
├── 8. DOCKER COMPOSE (B → I)
│   ├── compose.yaml: services, networks, volumes, depends_on (+ healthcheck conditions), env, profiles, build contexts, overrides, extends
│   ├── Local multi-tier stack (nginx + app + db + cache) as reference lab
│   └── compose watch / dev workflows
│
├── 9. REGISTRIES (B → I)
│   ├── Docker Hub (rate limits), GHCR, ECR (repositories, auth tokens, lifecycle policies, scanning, replication) [AWS], ACR (SKUs, tokens, geo-replication, tasks) [AZ]
│   ├── Authentication: docker login, credential helpers, short-lived tokens (aws ecr get-login-password, az acr login)
│   ├── Private registry basics (registry:2), pull-through caches, image promotion
│   └── Failures: auth expired, rate limits, manifest unknown, platform mismatch (exec format error)
│
├── 10. CONTAINER SECURITY (I → A) [SEC]
│   ├── Least privilege: non-root user, drop capabilities, read-only root FS, no privileged, no docker.sock mounts
│   ├── Secrets handling: not in image/ENV history; BuildKit secrets; runtime secret stores
│   ├── Base image hygiene, minimal attack surface, patch cadence, scanning in CI
│   ├── Runtime protections: seccomp/AppArmor, gVisor/Kata (overview), Falco (overview)
│   └── Common vulnerabilities: container escape classes, exposed Docker daemon, over-privileged mounts
│
├── 11. OBSERVABILITY & OPERATIONS (I)
│   ├── Logging drivers (json-file, local, journald, awslogs, fluentd), log rotation, stdout/stderr conventions
│   ├── Resource monitoring: docker stats, cAdvisor, Prometheus exporters
│   └── Health checks, restart policies, graceful shutdown, resource limit tuning
│
├── 12. ALTERNATIVES & ADJACENT TOOLS (I)
│   ├── Podman (rootless, daemonless, pods, systemd integration/Quadlet), nerdctl, Buildah, Skopeo
│   └── Dev tools: dive (layer inspection), ctop, lazydocker, devcontainers
│
└── 13. CONTAINERS ON CLOUD (PREVIEW; deep dive in module 13)
    ├── AWS: ECS (task/service), Fargate, ECR, App Runner, EKS
    └── Azure: ACI, Container Apps, ACR, App Service for Containers, AKS
```

## 2. LEVELED TABLE

| Level | Topics |
|---|---|
| (B) | run/ps/logs/exec, images & tags, basic Dockerfile, volumes, ports, Compose, Docker Hub |
| (I) | Multi-stage, layer cache, networking drivers, healthchecks, ECR/ACR, scanning, non-root, logging, BuildKit |
| (A) | Namespaces/cgroups by hand, OCI internals, seccomp/capabilities, signing/SBOM/provenance, rootless, debugging exit 137/139, multi-arch |

## 3. LABS (FREE, LOCAL)

- [ ] L5.1 Build a "container from scratch" with unshare/chroot/cgroups (no Docker)
- [ ] L5.2 Containerize a small API (Python/Node) with multi-stage Dockerfile; cut image size >70%; run as non-root
- [ ] L5.3 Compose stack: nginx → app → postgres + redis with healthchecks, volumes, and secrets
- [ ] L5.4 Inspect image layers with `dive`; compare alpine vs slim vs distroless
- [ ] L5.5 Scan with Trivy; fix findings; generate SBOM; sign with cosign (keyless or local key)
- [ ] L5.6 Trace container networking: veth, bridge, iptables NAT rules for a published port
- [ ] L5.7 Push to Docker Hub/GHCR, then to ECR (AWS) and ACR (Azure, when available)
- [ ] L5.8 Play with Docker / Killercoda container scenarios [verify availability]

## 4. TROUBLESHOOTING DRILLS

- [ ] Container exits immediately (CMD/ENTRYPOINT, missing env, crash)
- [ ] Exit code 137: OOM vs manual kill; set memory limits and observe
- [ ] "Port already allocated" / published but unreachable (bind address, firewall)
- [ ] DNS fails inside container; container can't reach internet
- [ ] Permission denied on bind-mounted volume (UID/GID)
- [ ] `exec format error` (arch mismatch)
- [ ] Image too large / cache never hits / builds slow
- [ ] Disk full from images, volumes, logs (`docker system df`)
- [ ] Zombie processes due to missing init

## 5. CAPSTONE / DONE WHEN

- [ ] Containerize and harden a 3-service app, publish to two registries, document threat model
- [ ] Explain, with commands, exactly what a container is at the kernel level
- [ ] Diagnose 5 broken containers from logs/inspect/strace only

## 6. OFFICIAL / FREE SOURCES

Docker docs (docs.docker.com) · OCI specs (opencontainers.org) · Linux man pages (namespaces, cgroups) · containerd & runc docs · Podman docs · Trivy docs · CNCF landscape · Amazon ECR & Azure Container Registry docs · Liz Rice, "Containers from Scratch" talk · Kubernetes docs (container concepts)
