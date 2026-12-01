# 13 — KUBERNETES & CLOUD CONTAINER PLATFORMS (K8S CORE, EKS, AKS, ECS, CONTAINER APPS)

> **Teaching contract (for ANY Claude session given this file):**
> This file lists WHAT to learn, not the explanations. Teach one leaf at a time, in file order, Basic → Intermediate → Advanced.
> For each leaf: plain-English concept + why it exists + analogy → exact verified kubectl/YAML/CLI → line-by-line / field-by-field breakdown → Reference Pattern (labels/selectors, Service→Pod, volume/PVC, env from ConfigMap/Secret) → tie-back → key takeaway → ⚠ NOTE → comparison tables.
> Comma-separated items on one line are separate leaf topics. Verify Kubernetes API versions, deprecations, EKS/AKS features and version support against current docs; never invent fields. Gap-check and add missing topics. Summary table + confirmation after each section.
> Levels: (B) (I) (A). Cloud tags: [AWS] [AZ] [BOTH]. Core tags: [OS] [CN] [DS/ALGO] [DM] [SE] [SEC] [PERF].
> Local practice cluster first (kind/minikube/k3d). Managed control planes (EKS/AKS) can incur cost — use briefly, or study via docs/sandboxes.

---

## 1. MINDMAP

```
KUBERNETES & CLOUD CONTAINER PLATFORMS
│
├── 1. WHY ORCHESTRATION (B)
│   ├── Problems: scheduling, scaling, self-healing, service discovery, rollouts, config/secrets, storage orchestration
│   ├── Declarative API & reconciliation (desired vs actual state, controllers) [SE] [DM]
│   ├── Kubernetes vs alternatives: ECS, Nomad, Docker Swarm, serverless containers (Fargate, Container Apps), PaaS
│   └── Decision matrix: when NOT to use Kubernetes
│
├── 2. KUBERNETES ARCHITECTURE (I → A)
│   ├── Control plane: kube-apiserver (REST, authN/Z, admission, watch), etcd (Raft consensus, backups) [DS/ALGO], kube-scheduler (filter/score, predicates), kube-controller-manager (controllers), cloud-controller-manager
│   ├── Node components: kubelet (pod lifecycle, probes, CRI), kube-proxy (iptables/IPVS/nftables modes), container runtime (containerd/CRI-O), CNI plugin, CSI driver, device plugins
│   ├── Request flow: kubectl apply → API server → etcd → controller → scheduler → kubelet → runtime → CNI/CSI → status updates (trace each hop) [OS] [CN]
│   ├── API machinery: resources, groups/versions/kinds, namespaced vs cluster-scoped, API discovery, server-side apply, finalizers, ownerReferences & garbage collection, watches/informers, resourceVersion, CRDs & operators
│   ├── Admission: validating/mutating webhooks, Pod Security Admission, ValidatingAdmissionPolicy, policy engines (Kyverno/OPA Gatekeeper overview)
│   ├── Cluster lifecycle: versions & skew policy, upgrade order (control plane → nodes), deprecations/API removals, certificates & rotation, backups (etcd snapshots)
│   └── High availability: multi-AZ control plane, node pools across zones, topology spread
│
├── 3. WORKLOAD OBJECTS (B → A)
│   ├── Pod: containers, init containers, sidecars (native sidecar containers), shared network/IPC/volumes, lifecycle (Pending → Running → Succeeded/Failed), restart policy, termination (SIGTERM, grace period, preStop hooks)
│   ├── Controllers: ReplicaSet, Deployment (strategy RollingUpdate maxSurge/maxUnavailable, rollout history/undo, revisionHistoryLimit, pause/resume), StatefulSet (stable identity, ordered rollout, volumeClaimTemplates, headless service), DaemonSet, Job, CronJob (concurrency policy, history limits)
│   ├── Probes: startup, readiness, liveness (HTTP/TCP/exec/gRPC); common misconfigurations causing restarts/outages
│   ├── Resources: requests vs limits, QoS classes (Guaranteed/Burstable/BestEffort), CPU throttling, OOMKill, eviction order, LimitRange, ResourceQuota, PriorityClass & preemption [OS] [PERF]
│   ├── Scheduling control: nodeSelector, node/pod affinity & anti-affinity, taints & tolerations, topologySpreadConstraints, PodDisruptionBudget, descheduler (overview)
│   ├── Config: ConfigMap & Secret (env, envFrom, volume mounts; update propagation), immutable configs, downward API, projected volumes
│   ├── Labels, selectors, annotations, namespaces, object naming; recommended labels
│   ├── Autoscaling: HPA (metrics-server, custom/external metrics), VPA, Cluster Autoscaler, Karpenter [AWS], KEDA (event-driven), node auto-provisioning [AZ]
│   └── Rollouts & strategies: rolling, recreate, blue/green & canary via Services/Ingress/Argo Rollouts, readiness gates
│
├── 4. KUBERNETES NETWORKING (I → A) [CN]
│   ├── Model: every pod has an IP; pod-to-pod without NAT; node-to-pod; CNI role; overlay vs routed/native VPC networking
│   ├── Services: ClusterIP, NodePort, LoadBalancer, ExternalName, headless; endpoints/EndpointSlices; kube-proxy dataplane (iptables vs IPVS vs eBPF replacements); session affinity; externalTrafficPolicy; internalTrafficPolicy
│   ├── DNS: CoreDNS, service/pod DNS names, search domains & ndots, DNS caching (NodeLocal DNSCache), common DNS failure patterns
│   ├── Ingress & Gateway API: ingress controllers (NGINX, AWS Load Balancer Controller, AGIC, Traefik, Envoy-based), IngressClass, TLS termination, cert-manager, path/host routing, annotations; Gateway/HTTPRoute resources
│   ├── NetworkPolicy: default deny, ingress/egress rules, namespace/pod selectors; CNI support requirements; Cilium/Calico overview
│   ├── CNI specifics: AWS VPC CNI (ENIs/IPs per pod, prefix delegation, IP exhaustion, security groups for pods, custom networking), Azure CNI (node subnet, overlay, Cilium-powered dataplane), kubenet (legacy) [verify current]
│   ├── Service mesh overview: Istio, Linkerd, Cilium mesh; mTLS, traffic shifting, observability; AWS App Mesh retirement note [verify]
│   └── Egress & external access: NAT, egress gateways, private clusters, API server access control
│
├── 5. STORAGE & STATE (I) [AWS] [AZ]
│   ├── Volumes: emptyDir, hostPath (avoid), projected, PersistentVolume, PersistentVolumeClaim, StorageClass (provisioner, reclaimPolicy, volumeBindingMode WaitForFirstConsumer, allowVolumeExpansion), access modes (RWO/ROX/RWX/RWOP), VolumeSnapshots
│   ├── CSI drivers: EBS CSI, EFS CSI, Azure Disk CSI, Azure Files CSI; zone affinity of disks; attach/detach limits
│   ├── StatefulSets for databases (and when to prefer managed DBs), backups with Velero (overview)
│   └── Troubleshooting: PVC Pending, multi-attach errors, zone mismatch, expand filesystem
│
├── 6. SECURITY (I → A) [SEC]
│   ├── AuthN/AuthZ: certificates, tokens, OIDC; RBAC (Role/ClusterRole/Bindings, aggregation), ServiceAccounts, least privilege, `kubectl auth can-i`
│   ├── Cloud identity integration: EKS access entries / aws-auth ConfigMap (legacy), IRSA & EKS Pod Identity; AKS Entra integration (Azure RBAC for K8s), Workload Identity (federated), managed identities
│   ├── Pod security: Pod Security Standards (privileged/baseline/restricted), securityContext (runAsNonRoot, readOnlyRootFilesystem, capabilities, seccompProfile), AppArmor/SELinux
│   ├── Secrets: base64 ≠ encryption; etcd encryption at rest (KMS); external secrets (External Secrets Operator, Secrets Store CSI Driver with Secrets Manager/Key Vault), sealed secrets/SOPS
│   ├── Supply chain: image scanning, admission policies for signed images, private registries & imagePullSecrets/ECR/ACR integration
│   ├── Runtime & audit: audit logs, Falco/Tetragon (overview), CIS Kubernetes benchmark, kube-bench, threat matrix awareness
│   └── Network security: private API endpoints, authorized IP ranges, NetworkPolicies, node hardening
│
├── 7. PACKAGING & DELIVERY (I)
│   ├── kubectl fluency: get/describe/logs/exec/port-forward/cp/apply/diff/delete/rollout/scale/top/events/explain/debug/edit/patch/label/annotate/cordon/drain/taint/auth can-i/config contexts; output formats (-o yaml/json/jsonpath/custom-columns/wide), kubectl plugins (krew), k9s, stern, kubectx/kubens
│   ├── Helm: charts, values, templates (Go templating), helpers, hooks, dependencies, releases, upgrade/rollback, OCI registries, helm template/lint/diff
│   ├── Kustomize: bases/overlays, patches, generators, components
│   ├── GitOps: Argo CD/Flux (see module 12); progressive delivery
│   └── Operators & CRDs: concept, examples (cert-manager, ExternalDNS, Prometheus Operator), writing CRDs (overview)
│
├── 8. OBSERVABILITY & OPERATIONS (I → A)
│   ├── Metrics: metrics-server, kube-state-metrics, node-exporter, Prometheus + Grafana, Container Insights (CloudWatch) [AWS], Azure Monitor Container Insights/managed Prometheus [AZ]
│   ├── Logging: stdout/stderr, node-level agents (Fluent Bit), Loki/ELK, CloudWatch Logs, Log Analytics
│   ├── Tracing: OpenTelemetry in clusters; events (kubectl get events), kubelet & API server metrics
│   ├── Operational tasks: node maintenance (cordon/drain/PDB), upgrades (blue/green node pools), capacity planning, cost allocation (requests, Kubecost overview), cluster cleanup
│   └── SLOs for platform: API latency, pod startup time, scheduling latency
│
├── 9. AWS CONTAINER SERVICES (B → A) [AWS]
│   ├── EKS: managed control plane, versions & support windows, managed node groups vs self-managed vs Fargate profiles vs Karpenter vs EKS Auto Mode [verify current], add-ons (VPC CNI, CoreDNS, kube-proxy, EBS CSI), networking & IP planning, endpoint access (public/private), authentication/authorization (access entries), logging (control plane logs), upgrades, cost model (control plane hourly fee + nodes), eksctl & Terraform modules
│   ├── ECS: clusters, task definitions (containers, CPU/memory, roles: task role vs execution role, logging, secrets), services (desired count, deployment types, circuit breaker), launch types (Fargate vs EC2), capacity providers, networking modes (awsvpc), service discovery (Cloud Map), Service Connect, ALB integration, autoscaling (target tracking), scheduled/one-off tasks, ECS Exec, blue/green with CodeDeploy
│   ├── ECR (repos, policies, scanning, lifecycle, replication), App Runner (overview), Lightsail containers (overview)
│   └── Choosing ECS vs EKS vs Fargate vs App Runner vs Lambda containers
│
├── 10. AZURE CONTAINER SERVICES (B → A) [AZ]
│   ├── AKS: managed control plane (Free/Standard/Premium tiers; uptime SLA), node pools (system vs user, Linux/Windows, VMSS-backed, spot), cluster autoscaler & node auto-provisioning (Karpenter-based) [verify], networking (Azure CNI overlay / node subnet / Cilium), ingress (App Routing add-on/NGINX, Application Gateway for Containers/AGIC), identity (Entra ID integration, managed identity, Workload Identity), policy (Azure Policy for K8s), monitoring (Container Insights, managed Prometheus/Grafana), upgrades (auto-upgrade channels, maintenance windows, node image upgrades), private clusters, cost (control plane tier + VMs), AKS Automatic overview [verify]
│   ├── Azure Container Apps: environments, apps, revisions, ingress, scaling rules (KEDA HTTP/queue/cron), jobs, Dapr, workload profiles (consumption/dedicated), VNet integration, managed identity
│   ├── ACI (single/group containers), App Service for Containers, ACR (SKUs, geo-replication, tasks, private link, tokens/RBAC)
│   └── Choosing AKS vs Container Apps vs ACI vs App Service
│
└── 11. KUBERNETES TROUBLESHOOTING (I → A)
    ├── Method: `kubectl get` → `describe` (events!) → `logs` (--previous) → `exec`/`debug` → node level (kubelet, journal) → cloud level (IAM, LB, disk, network)
    ├── Pod states: Pending (unschedulable: resources, taints, affinity, PVC, quota; Insufficient cpu/memory; node selector), ContainerCreating (CNI/IP exhaustion, volume attach/mount, image pull), ImagePullBackOff/ErrImagePull (name/tag, auth to ECR/ACR, network/NAT, rate limits, platform mismatch), CrashLoopBackOff (app crash, bad config, missing secret/env, probes killing, permissions, OOMKilled exit 137), CreateContainerConfigError (missing ConfigMap/Secret key), Error/Completed jobs, Terminating stuck (finalizers, node down), Evicted (node pressure/ephemeral storage), OOMKilled (limit too low, memory leak), Unknown/NodeLost
    ├── Service issues: no endpoints (selector/label mismatch, readiness failing), port/targetPort mismatch, DNS failures (CoreDNS down/ndots/NetworkPolicy blocking DNS), kube-proxy/CNI problems, ExternalTrafficPolicy source IP loss, LoadBalancer stuck <pending> (controller/permissions/subnet tags/quota)
    ├── Ingress/LB: 502/503/504 (readiness, health-check path, target group registration, SG rules, idle timeout), certificate/cert-manager failures, wrong ingress class, host/path rules
    ├── Node issues: NotReady (kubelet, disk/memory pressure, CNI, instance/VM health, network, certificates), cordon/drain stuck (PDB), autoscaler not scaling (pending reasons, max node group, quotas, taints), IP exhaustion (VPC CNI/Azure CNI subnet sizing)
    ├── Control plane/API: kubectl timeouts/forbidden (RBAC, kubeconfig/context expired token, private endpoint access), admission webhook failures blocking deploys, etcd/API latency, deprecated API removal after upgrade
    ├── Storage: PVC Pending (StorageClass, WaitForFirstConsumer, zone), attach/mount errors (multi-attach, device busy), permission denied on volumes (fsGroup)
    ├── Performance: CPU throttling (limits), noisy neighbors, HPA flapping/not scaling (metrics-server, requests missing), slow rollouts (readiness/maxUnavailable), cold pods (image pull time)
    └── Cloud integration failures: IRSA/Workload Identity misconfig (AccessDenied from pod), EBS/Azure Disk limits, subnet/NSG blocks, quota exhaustion, upgrade failures (PDB, add-on versions)
```

## 2. LEVELED TABLE

| Level | Topics |
|---|---|
| (B) | Pods, Deployments, Services, ConfigMaps/Secrets, kubectl basics, namespaces, local cluster, ECS/Container Apps concepts |
| (I) | Probes, resources/QoS, Ingress, PV/PVC, HPA, RBAC, Helm/Kustomize, EKS/AKS basics, IRSA/Workload Identity, NetworkPolicy |
| (A) | Architecture internals (etcd/scheduler), CNI internals, admission control, cluster upgrades, Karpenter/NAP, policy engines, operators/CRDs, multi-cluster, advanced debugging |

## 3. AWS ↔ AZURE MAPPING

| Concept | AWS | Azure |
|---|---|---|
| Managed Kubernetes | EKS | AKS |
| Serverless nodes | Fargate (EKS/ECS) | Virtual nodes (ACI) / Container Apps |
| Container orchestrator (non-K8s) | ECS | Container Apps / ACI |
| Node autoscaling | Cluster Autoscaler / Karpenter | Cluster Autoscaler / Node auto-provisioning |
| Pod cloud identity | IRSA / Pod Identity | Workload Identity |
| Cluster RBAC integration | Access entries (IAM) | Entra ID + Azure RBAC for K8s |
| Pod networking | VPC CNI | Azure CNI (overlay/node subnet) |
| Ingress to cloud LB | AWS Load Balancer Controller (ALB/NLB) | App Gateway for Containers/AGIC / App Routing |
| Registry | ECR | ACR |
| Container monitoring | Container Insights | Container Insights / managed Prometheus |
| K8s policy | Kyverno/Gatekeeper | Azure Policy for K8s (Gatekeeper-based) |

## 4. LABS (FREE LOCAL FIRST; CLOUD CLUSTERS BRIEFLY AND TORN DOWN SAME DAY)

- [ ] L13.1 `kind` multi-node cluster; deploy app with Deployment + Service + Ingress (NGINX); rolling update/rollback
- [ ] L13.2 Break and fix 20 pod failures (bad image, wrong port, missing secret, failing probes, OOM, taints, quota, PVC)
- [ ] L13.3 Configure HPA with metrics-server + load generation; observe scaling & flapping
- [ ] L13.4 NetworkPolicy default-deny + selective allow; verify with test pods
- [ ] L13.5 RBAC: namespace-scoped developer role; test with `auth can-i` and impersonation
- [ ] L13.6 Helm chart from scratch; Kustomize overlays (dev/prod)
- [ ] L13.7 Install Prometheus/Grafana (kube-prometheus-stack); build SLO dashboard + alerts
- [ ] L13.8 ECS Fargate service behind an ALB (short-lived); read task logs; trigger deployment circuit breaker
- [ ] L13.9 EKS/AKS short-lived lab or docs-driven walkthrough: IRSA/Workload Identity, Load Balancer controller, node scaling; destroy immediately
- [ ] L13.10 Killercoda/Play with Kubernetes scenarios (CKA/CKAD-style) [verify availability]

## 5. TROUBLESHOOTING DRILLS

- [ ] CrashLoopBackOff root-causing in 5 minutes with describe/logs --previous
- [ ] Service has no endpoints — selector/readiness
- [ ] ImagePullBackOff from private ECR/ACR
- [ ] Node NotReady and pods evicted — diagnose kubelet/disk
- [ ] Ingress 502 — health check path/targets/SG
- [ ] Pending pods due to IP exhaustion/limits/taints
- [ ] AccessDenied from a pod calling AWS/Azure APIs — identity federation chain
- [ ] Cluster upgrade blocked by PDB / deprecated API

## 6. CAPSTONE / DONE WHEN

- [ ] Deploy a production-style app (3 services, ingress, TLS, autoscaling, policies, secrets from cloud vault, monitoring, alerts) on a local cluster and describe its EKS and AKS deployments precisely
- [ ] Trace a kubectl apply through every component in the cluster and cloud
- [ ] Debug 15 unseen broken manifests/cluster states quickly
- [ ] CKA/CKAD readiness (if pursuing)

## 7. OFFICIAL SOURCES

Kubernetes documentation (concepts, tasks, reference) · Kubernetes the Hard Way (Kelsey Hightower, free) · EKS User Guide & EKS Best Practices Guides · Amazon ECS Developer Guide · AKS documentation & AKS baseline architecture · Azure Container Apps docs · CNCF landscape & security whitepapers · Helm docs · Kustomize docs · Cilium/Calico docs · CKA/CKAD curricula (CNCF)
