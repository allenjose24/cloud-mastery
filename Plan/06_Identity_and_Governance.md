# 06 — IDENTITY, ACCESS & GOVERNANCE (AWS IAM ↔ MICROSOFT ENTRA + AZURE RBAC)

> **Teaching contract (for ANY Claude session given this file):**
> This file lists WHAT to learn, not the explanations. Teach one leaf at a time, in file order, Basic → Intermediate → Advanced.
> For each leaf: plain-English concept + why it exists + analogy → exact verified command/config/policy JSON → line-by-line / field-by-field breakdown → tie-back → key takeaway → ⚠ NOTE → AWS ↔ Azure comparison table.
> Comma-separated items on one line are separate leaf topics. Verify service names/features against current docs (Azure naming changes often); never invent policy syntax. Gap-check and add missing topics. Summary table + confirmation after each section.
> Levels: (B) (I) (A). Cloud tags: [AWS] [AZ] [BOTH]. Core tags: [SEC] primarily.
> Teaching order: concept → AWS → Azure → side-by-side → troubleshooting. First half of every Phase-3 module follows this order.

---

## 1. MINDMAP

```
IDENTITY, ACCESS & GOVERNANCE
│
├── 1. IDENTITY FUNDAMENTALS (B → I) [SEC]
│   ├── AuthN vs AuthZ vs accounting/audit; identities: human, workload/machine, federated, external
│   ├── Principals, resources, actions, conditions; least privilege; separation of duties; just-in-time access
│   ├── Access models: ACL, RBAC, ABAC, ReBAC, PBAC; deny-by-default
│   ├── Credentials: passwords, access keys, tokens, certificates, passkeys/FIDO2, TOTP, hardware keys; short-lived vs long-lived
│   ├── Protocols: SAML 2.0, OAuth 2.0 (auth code + PKCE, client credentials, device code, refresh), OpenID Connect, JWT (header/payload/signature, claims: iss, sub, aud, exp, nbf, iat), Kerberos & NTLM (overview), LDAP, SCIM, RADIUS (overview)
│   ├── SSO & federation concepts; IdP vs SP; trust relationships; token validation
│   └── MFA types, phishing resistance, break-glass accounts
│
├── 2. AWS ACCOUNT & ORG STRUCTURE (B → I) [AWS]
│   ├── Account as the isolation boundary; root user (what only root can do), account ID, aliases
│   ├── AWS Organizations: management account, OUs, member accounts, consolidated billing
│   ├── Service Control Policies (SCP) & guardrail strategy; declarative policies/resource control policies (overview) [verify current]
│   ├── Control Tower & landing zone concepts; account vending; multi-account strategy (security, log archive, shared services, workloads)
│   └── Regions: enabling opt-in regions, global vs regional services
│
├── 3. AWS IAM (B → A) [AWS]
│   ├── Entities: users, groups, roles, instance profiles, service-linked roles, access keys, MFA devices
│   ├── Policy types: identity-based (AWS managed, customer managed, inline), resource-based (bucket/KMS/SQS/Lambda…), permissions boundaries, session policies, SCPs, ACLs, endpoint policies
│   ├── Policy JSON grammar: Version, Statement, Sid, Effect, Principal, NotPrincipal, Action, NotAction, Resource, NotResource, Condition (operators, keys, ForAllValues/ForAnyValue, IfExists)
│   ├── Policy variables & tags (aws:PrincipalTag, aws:RequestTag, aws:ResourceTag), global condition keys (aws:SourceIp, aws:SourceVpce, aws:MultiFactorAuthPresent, aws:PrincipalOrgID, aws:SecureTransport)
│   ├── Evaluation logic: default deny → explicit deny wins → SCP/boundary/session intersect → allow; same-account vs cross-account (both sides must allow unless resource-based principal trust) [DM] (set logic)
│   ├── STS: AssumeRole, AssumeRoleWithSAML/WebIdentity, GetSessionToken, session duration, role chaining limits, ExternalId (confused deputy), source identity, session tags
│   ├── Trust policy vs permission policy for roles; cross-account roles; service roles; passrole (iam:PassRole) [SEC]
│   ├── Workload identities: EC2 instance profiles & IMDSv2, ECS task roles, EKS IRSA / Pod Identity, Lambda execution roles, GitHub Actions OIDC federation
│   ├── IAM Identity Center (SSO): users/groups, permission sets, assignments, external IdP, CLI SSO
│   ├── Cognito (user pools vs identity pools) — app end-user identity
│   ├── Hygiene & detection: credential report, access advisor/last-accessed, IAM Access Analyzer (external access, unused access, policy validation/generation), policy simulator, CloudTrail for IAM events, password policy, key rotation
│   ├── Tooling: CLI profiles (config/credentials files, credential_process, sso), environment variables precedence, SDK credential provider chain
│   └── Advanced: ABAC at scale, permission boundaries for delegated admin, resource control, KMS key policies + grants interplay, VPC endpoint policies, org-wide conditions
│
├── 4. AZURE TENANT, SUBSCRIPTION & ARM HIERARCHY (B → I) [AZ]
│   ├── Microsoft Entra tenant vs Azure subscription vs resource group vs resource; billing scopes
│   ├── Management groups, hierarchy depth, inheritance of RBAC/Policy
│   ├── Subscription types, offer types, quotas/limits per subscription/region, resource providers & registration
│   ├── Landing zones: Cloud Adoption Framework (CAF), Azure landing zones, naming & tagging standards
│   └── ARM: control-plane API, declarative deployment scopes (tenant, MG, subscription, RG)
│
├── 5. MICROSOFT ENTRA ID & AZURE RBAC (B → A) [AZ]
│   ├── Entra objects: users, groups (security/M365, dynamic), guest users (B2B), devices, administrative units, app registrations, enterprise applications (service principals), managed identities (system-assigned vs user-assigned), workload identity federation
│   ├── Azure RBAC: role definitions (Actions, NotActions, DataActions, NotDataActions), assignments (principal + role + scope), built-in roles (Owner, Contributor, Reader, User Access Administrator, data-plane roles), custom roles, deny assignments, conditions (ABAC for storage)
│   ├── Entra roles vs Azure roles (two separate systems), elevated access toggle for Global Admin
│   ├── Authentication: MFA, passwordless, Conditional Access (signals, controls), Identity Protection, SSPR, authentication methods
│   ├── Privileged Identity Management (PIM): eligible vs active, approvals, access reviews, time-bound
│   ├── Hybrid identity: Entra Connect Sync/Cloud Sync, password hash sync, pass-through auth, federation (AD FS), seamless SSO; Domain Services (overview)
│   ├── External identities: B2B collaboration, External ID (customers) [verify current naming]
│   ├── Token flows & MSAL; az login modes (interactive, device code, service principal, managed identity); az account get-access-token
│   ├── Managed identity usage: IMDS endpoint 169.254.169.254, Key Vault/Storage access without secrets, role assignment propagation delay
│   └── Auditing: sign-in logs, audit logs, Activity Log, diagnostic settings
│
├── 6. GOVERNANCE & GUARDRAILS (I → A)
│   ├── Azure Policy: definitions, initiatives, effects (Deny, Audit, Append, Modify, DeployIfNotExists, AuditIfNotExists, Disabled), assignment scopes, exemptions, remediation tasks, compliance state; policy-as-code
│   ├── Resource locks (CanNotDelete/ReadOnly); tags & tag inheritance; Azure Resource Graph (KQL for inventory); Cost Management scopes; Blueprints (retired/deprecated → Template Specs, Deployment Stacks) [verify]
│   ├── AWS equivalents: SCPs, Config rules & conformance packs, Tag Policies, Service Catalog, Control Tower controls, Resource Explorer, Cost Allocation Tags, Budgets actions
│   ├── Tagging strategy: mandatory tags (owner, env, app, cost-center, expiry), enforcement, drift
│   ├── Quotas & limits management: Service Quotas (AWS), quota requests (Azure), capacity reservations
│   ├── Billing governance: budgets, anomaly alerts, showback/chargeback, free-tier tracking
│   └── Compliance & audit evidence: CloudTrail/Config/Audit Manager vs Activity Log/Policy/Defender regulatory compliance
│
├── 7. SECRETS & CERTIFICATES ACCESS (I) [SEC] (details in module 15)
│   ├── Secrets Manager / SSM Parameter Store vs Azure Key Vault access patterns
│   ├── No long-lived keys in code; workload identity > secrets
│   └── Rotation concepts
│
├── 8. FEDERATION FOR CI/CD & WORKLOADS (I → A) [SEC]
│   ├── GitHub Actions OIDC → AWS IAM role (trust policy conditions on sub/aud) 
│   ├── GitHub Actions OIDC → Entra workload identity federation (federated credentials)
│   ├── Kubernetes service accounts → cloud IAM (IRSA, EKS Pod Identity, AKS Workload Identity)
│   └── Cross-cloud federation patterns (AWS ↔ Azure) (A)
│
└── 9. IDENTITY TROUBLESHOOTING (I → A)
    ├── AccessDenied/UnauthorizedOperation decoding: implicit vs explicit deny, which policy layer blocked (identity, resource, boundary, SCP, session, KMS, VPC endpoint)
    ├── Decode authorization messages (aws sts decode-authorization-message); CloudTrail errorCode/errorMessage; Access Analyzer policy validation
    ├── Azure: AuthorizationFailed vs AuthenticationFailed vs 403 data-plane; RBAC propagation delay; scope mismatch; Conditional Access blocks; token audience/tenant mismatch; missing resource provider registration; Policy denial messages (RequestDisallowedByPolicy)
    ├── 401 vs 403 semantics; expired tokens/clock skew; wrong profile/subscription/tenant; MFA required but absent
    └── Break-glass & lockout recovery procedures
```

## 2. LEVELED TABLE

| Level | Topics |
|---|---|
| (B) | AuthN/AuthZ, MFA, IAM users/groups/roles/policies, Entra users/groups, RBAC scopes, tagging, subscriptions/accounts |
| (I) | Policy JSON & evaluation, STS/AssumeRole, instance profiles/managed identities, Identity Center, PIM, Conditional Access, Azure Policy/SCP, OIDC federation |
| (A) | Boundaries/ABAC at scale, cross-account design, ExternalId, Access Analyzer, deny assignments, workload identity federation, authorization message decoding |

## 3. AWS ↔ AZURE MAPPING

| Concept | AWS | Azure |
|---|---|---|
| Top-level isolation | Account | Subscription (inside Entra tenant) |
| Org structure | Organizations / OUs | Management groups |
| Directory | IAM (accounts) + Identity Center | Microsoft Entra ID |
| Authorization | IAM policies (JSON) | Azure RBAC role definitions + assignments |
| Hard guardrails | SCPs | Azure Policy (Deny) + RBAC deny assignments |
| Machine identity | IAM role / instance profile | Managed identity / service principal |
| JIT admin | (Identity Center + custom) | PIM |
| Conditional access | IAM conditions / Identity Center | Conditional Access |
| Audit trail | CloudTrail | Activity Log + Entra logs |
| Inventory/query | AWS Config / Resource Explorer | Azure Resource Graph |
| Cross-account/tenant | AssumeRole | Guest/Lighthouse, RBAC across tenants |

## 4. LABS (FREE TIER SAFE)

- [ ] L6.1 Create an Organization/OU (if allowed) or simulate with two accounts; apply an SCP that denies a region
- [ ] L6.2 Write IAM policies of increasing complexity (S3 prefix-scoped, MFA-required, tag-based) and test with the policy simulator
- [ ] L6.3 Build cross-account/assume-role flow with ExternalId; inspect the STS credentials; use `aws sts get-caller-identity` at each step
- [ ] L6.4 Give an EC2 an instance profile; call S3 without keys; test IMDSv2 vs v1
- [ ] L6.5 Set up GitHub Actions OIDC to AWS (no static keys) and to Azure (federated credential)
- [ ] L6.6 Azure: create custom role, assign at RG scope, test with a service principal; use managed identity to read Key Vault/Storage
- [ ] L6.7 Azure Policy: deny non-approved regions, require tags, DeployIfNotExists diagnostic settings
- [ ] L6.8 Run IAM Access Analyzer, credential report; fix findings

## 5. TROUBLESHOOTING DRILLS

- [ ] "AccessDenied" with an Allow present: find the blocking layer (SCP/boundary/resource policy/KMS)
- [ ] AssumeRole fails: trust policy principal, conditions, MFA, session duration
- [ ] Role works from console but not CLI (profile/region/credential order)
- [ ] Azure role assignment "not working" (propagation, wrong scope, data-plane vs control-plane role)
- [ ] Managed identity can't read Key Vault (RBAC vs access policy model, network rules)
- [ ] OIDC federation: subject claim mismatch
- [ ] Leaked access key response: disable, rotate, audit CloudTrail, scope blast radius
- [ ] Locked out by Conditional Access / MFA / SCP — recovery path

## 6. CAPSTONE / DONE WHEN

- [ ] Design a 3-environment, multi-account/multi-subscription identity model with guardrails and break-glass
- [ ] Debug 10 unseen authorization failures quickly using logs and policy evaluation logic
- [ ] Explain IAM evaluation order and Azure RBAC/Policy interplay on a whiteboard

## 7. OFFICIAL SOURCES

AWS IAM User Guide & Policy Evaluation Logic · AWS Organizations & Control Tower docs · IAM Identity Center docs · AWS Security Reference Architecture · Microsoft Entra documentation · Azure RBAC docs · Azure Policy docs · Cloud Adoption Framework / Azure Landing Zones · Microsoft Learn SC-900/AZ-900/AZ-104 identity modules · OAuth 2.0/OIDC specs (RFC 6749, OIDC Core)
