# Security & Compliance

## 1. Threat Model Summary

### Attack Surface

| Surface | Threats | Controls |
|---------|---------|----------|
| Public API | Injection, broken auth, BOLA | WAF, input validation, JWT + RBAC, rate limiting |
| Inter-service | Lateral movement, spoofing | mTLS (Istio), NetworkPolicy, least-privilege IAM |
| Data at rest | Unauthorized access, exfiltration | AES-256 encryption (KMS), per-tenant keys, access logging |
| Supply chain | Compromised dependencies, base images | Image scanning (Trivy), SBOM generation, signed images |
| Insider | Privilege escalation, data theft | RBAC, audit logging, break-glass procedures, SSO + MFA |
| AI/ML | Model extraction, prompt injection, data poisoning | Input sanitization, output filtering, model access controls |

## 2. Identity & Access Management

### AWS IAM Strategy

```
┌──────────────────────────────────────────────────┐
│  AWS SSO (IAM Identity Center)                    │
│                                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │ Admin    │  │ Developer│  │ ReadOnly │       │
│  │ Role     │  │ Role     │  │ Role     │       │
│  │          │  │          │  │          │       │
│  │ Prod:    │  │ Prod:    │  │ All:     │       │
│  │ Full     │  │ Read +   │  │ Read     │       │
│  │          │  │ Deploy   │  │ Only     │       │
│  │ Dev:     │  │          │  │          │       │
│  │ Full     │  │ Dev:     │  │          │       │
│  │          │  │ Full     │  │          │       │
│  └──────────┘  └──────────┘  └──────────┘      │
└──────────────────────────────────────────────────┘
```

### Kubernetes RBAC

```yaml
# Per-team ClusterRole (example: platform-engineer)
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: platform-engineer
rules:
  - apiGroups: [""]
    resources: ["pods", "services", "configmaps"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments", "statefulsets"]
    verbs: ["get", "list", "watch", "update", "patch"]
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get", "list"]   # No create/delete for secrets

---
# Tenant-scoped Role (auto-generated per tenant namespace)
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: tenant-viewer
  namespace: tenant-acme
rules:
  - apiGroups: [""]
    resources: ["pods", "services", "events"]
    verbs: ["get", "list", "watch"]
```

### Pod Identity (IRSA Replacement)

```yaml
# EKS Pod Identity — each service gets minimum-privilege IAM role
apiVersion: v1
kind: ServiceAccount
metadata:
  name: core-api
  namespace: platform
  annotations:
    eks.amazonaws.com/pod-identity-association: core-api-role

# IAM Role: core-api-role
# Permissions:
#   - s3:GetObject on app-uploads bucket (tenant-scoped prefix)
#   - secretsmanager:GetSecretValue on app secrets (specific ARNs)
#   - sqs:SendMessage/ReceiveMessage on specific queues
#   - NO admin, NO broad wildcards
```

## 3. Secrets Management

### Architecture

```
┌──────────────────┐      ┌───────────────────────┐
│ AWS Secrets      │      │  External Secrets      │
│ Manager          │◄────►│  Operator (ESO)        │
│                  │      │                        │
│ • DB credentials │      │  Syncs secrets to K8s  │
│ • API keys       │      │  SecretStore objects    │
│ • Tenant keys    │      │                        │
└──────────────────┘      └───────────────────────┘
```

### Secret Rotation

| Secret Type | Rotation Frequency | Method |
|-------------|-------------------|--------|
| Database credentials | 30 days | Secrets Manager automatic rotation (Lambda) |
| API keys (internal) | 90 days | Secrets Manager + ESO sync |
| Tenant API keys | On request / 365 days | Application-managed, hashed in DB |
| TLS certificates | Auto (ACM) | ACM auto-renewal 60 days before expiry |
| mTLS certificates | 24 hours | Istio CA auto-rotation |
| KMS keys | Annual | AWS-managed automatic rotation |

### Zero-Secret-in-Git Policy

- Pre-commit hook: `gitleaks` scans for secrets patterns
- CI check: `trufflehog` scan on every PR
- Runtime: ESO pulls secrets from Secrets Manager → K8s Secrets → Pod env/volume
- Developer machines: `aws-vault` for credential management

## 4. Encryption

### In Transit

| Path | Protocol | Certificate |
|------|----------|-------------|
| Client → CloudFront | TLS 1.3 | ACM (RSA 2048 / ECDSA P-256) |
| CloudFront → ALB | TLS 1.2+ | ACM (internal) |
| ALB → Istio Gateway | TLS 1.2+ | ACM |
| Service → Service | mTLS (TLS 1.3) | Istio CA (auto-rotated) |
| App → Aurora | TLS 1.2+ | RDS CA (require SSL) |
| App → Redis | TLS 1.2+ | ElastiCache in-transit encryption |

### At Rest

| Data Store | Encryption | Key Management |
|-----------|------------|----------------|
| Aurora | AES-256 | AWS KMS (CMK per environment) |
| S3 | AES-256 (SSE-KMS) | Per-tenant CMK for uploads, shared CMK for platform data |
| EBS (node volumes) | AES-256 | AWS KMS (default key) |
| Redis | AES-256 | ElastiCache at-rest encryption |
| SQS | AES-256 (SSE-KMS) | AWS KMS (shared CMK) |

## 5. Network Security

### Security Groups (Defense in Depth)

```
Internet → ALB SG (443 from 0.0.0.0/0)
  → Node SG (ALB SG → node ports)
    → Database SG (Node SG → 5432)
    → Redis SG (Node SG → 6379)
```

### OPA/Gatekeeper Policies

```yaml
# Deny privileged containers
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sPSPPrivilegedContainer
metadata:
  name: deny-privileged
spec:
  match:
    kinds:
      - apiGroups: [""]
        kinds: ["Pod"]
    excludedNamespaces: ["kube-system", "istio-system"]

---
# Require resource limits
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sContainerLimits
metadata:
  name: require-limits
spec:
  match:
    kinds:
      - apiGroups: [""]
        kinds: ["Pod"]
  parameters:
    cpu: "4"
    memory: "8Gi"

---
# Deny latest tag
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sDisallowedTags
metadata:
  name: no-latest-tag
spec:
  match:
    kinds:
      - apiGroups: [""]
        kinds: ["Pod"]
  parameters:
    tags: ["latest"]
```

## 6. Container Security

### Image Pipeline

```
Developer → Dockerfile → GitHub Actions CI
  → Build image (multi-stage, distroless base)
  → Trivy scan (CRITICAL/HIGH = fail)
  → SBOM generation (Syft)
  → Sign image (cosign + Sigstore)
  → Push to ECR
  → Admission controller verifies signature before deploy
```

### Runtime Security

| Control | Tool | Purpose |
|---------|------|---------|
| Image admission | Kyverno/Gatekeeper | Only signed images from trusted ECR repos |
| Runtime monitoring | Falco | Detect anomalous behavior (shell exec, file access, network) |
| File integrity | Falco | Alert on unexpected file modifications in containers |
| Network monitoring | Istio + Calico | Detect unexpected outbound connections |

## 7. Compliance Framework

### SOC 2 Type II Readiness

| Control Domain | Implementation |
|---------------|---------------|
| CC1: Control Environment | AWS Organizations SCPs, IAM policies documented |
| CC2: Communication | Security policies in Confluence, incident response plan |
| CC3: Risk Assessment | Quarterly threat modeling, automated vulnerability scanning |
| CC5: Control Activities | Automated policy enforcement (OPA), CI/CD gates |
| CC6: Logical Access | SSO + MFA, RBAC, audit logging, least privilege |
| CC7: System Operations | Observability stack, alerting, incident management (PagerDuty) |
| CC8: Change Management | GitOps (Argo CD), PR reviews, automated testing |
| CC9: Risk Mitigation | DR plan, backup validation, chaos engineering |

### HIPAA Readiness (if needed)

| Requirement | Implementation |
|-------------|---------------|
| Access Controls (§164.312(a)) | RBAC, MFA, session timeouts |
| Audit Controls (§164.312(b)) | Immutable audit log, CloudTrail |
| Integrity Controls (§164.312(c)) | Checksums, signed artifacts |
| Transmission Security (§164.312(e)) | TLS everywhere, mTLS between services |
| Encryption (§164.312(a)(2)(iv)) | AES-256 at rest, per-tenant keys |
| BAA | AWS BAA in place, vendor BAAs for third-party services |

### Automated Compliance

```
┌──────────────────────────────────────────────┐
│  Compliance as Code Pipeline                  │
│                                               │
│  AWS Config Rules → Evaluate compliance       │
│  ├── encrypted-volumes                        │
│  ├── restricted-ssh                           │
│  ├── s3-bucket-public-read-prohibited         │
│  ├── rds-storage-encrypted                    │
│  └── iam-user-mfa-enabled                     │
│                                               │
│  SecurityHub → Aggregate findings             │
│  ├── AWS Foundational Security Best Practices │
│  ├── CIS AWS Foundations Benchmark            │
│  └── Custom controls                          │
│                                               │
│  GuardDuty → Threat detection                 │
│  ├── Unusual API calls                        │
│  ├── Cryptocurrency mining                    │
│  └── Compromised credentials                  │
│                                               │
│  Non-compliant → SNS → PagerDuty alert        │
└──────────────────────────────────────────────┘
```

## 8. Incident Response

### Severity Levels

| Level | Definition | Response Time | Examples |
|-------|-----------|---------------|----------|
| SEV-1 | Service down, data breach | 15 min | Full outage, unauthorized data access |
| SEV-2 | Degraded service, security finding | 30 min | Partial outage, GuardDuty HIGH finding |
| SEV-3 | Non-critical issue | 4 hours | Config drift, minor vulnerability |
| SEV-4 | Informational | Next business day | Low-severity scan finding |

### Response Process

```
Detection → PagerDuty Alert → Incident Commander
  → Triage (5 min): Severity, blast radius, customer impact
  → Containment (15 min): Isolate affected systems
  → Eradication: Fix root cause
  → Recovery: Restore service, verify
  → Post-Incident: Blameless review within 48h, publish findings
```
