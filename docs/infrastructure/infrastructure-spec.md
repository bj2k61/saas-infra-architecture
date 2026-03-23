# Infrastructure Specifications

## 1. AWS Account Strategy

### Organization Structure

```
AWS Organization (Management Account)
├── Security OU
│   └── Security Account (GuardDuty, Security Hub, Config)
├── Infrastructure OU
│   └── Shared Services Account (DNS, ECR, Artifact Registry)
├── Workload OU
│   ├── Dev Account
│   ├── Staging Account
│   └── Production Account
└── Sandbox OU
    └── Developer Sandbox Accounts
```

**Why multi-account:** Blast radius containment, billing isolation, IAM boundary enforcement. AWS Organizations SCPs provide guardrails across all accounts (e.g., deny region outside us-east-1/us-west-2, deny root user API calls).

## 2. EKS Cluster Architecture

### Cluster Configuration

| Parameter | Dev | Staging | Production |
|-----------|-----|---------|------------|
| K8s Version | 1.30 | 1.30 | 1.30 (lagging by 1 minor) |
| Control Plane | Managed | Managed | Managed (extended support) |
| Node Groups | 1 (mixed) | 2 (app + GPU) | 3 (app + system + GPU) |
| Availability Zones | 2 | 2 | 3 |
| Max Nodes (app) | 10 | 20 | 100 |
| Max Nodes (GPU) | 2 | 4 | 20 |
| Cluster Autoscaler | Karpenter | Karpenter | Karpenter |

### Node Group Specifications

#### Application Nodes (General Workloads)

```yaml
# Karpenter NodePool
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: app-workloads
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand"]        # Production: on-demand only
        - key: node.kubernetes.io/instance-type
          operator: In
          values: ["m7i.xlarge", "m7i.2xlarge", "m6i.xlarge", "m6i.2xlarge"]
        - key: topology.kubernetes.io/zone
          operator: In
          values: ["us-east-1a", "us-east-1b", "us-east-1c"]
      nodeClassRef:
        name: default
  limits:
    cpu: "400"          # Max 400 vCPUs across all app nodes
    memory: "1600Gi"
  disruption:
    consolidationPolicy: WhenUnderutilized
    expireAfter: 720h   # 30 days max node age
```

#### GPU Nodes (AI Inference)

```yaml
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: gpu-inference
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]   # Spot for batch, on-demand for real-time
        - key: node.kubernetes.io/instance-type
          operator: In
          values: ["g5.xlarge", "g5.2xlarge", "g5.4xlarge"]
        - key: nvidia.com/gpu
          operator: Exists
      taints:
        - key: nvidia.com/gpu
          effect: NoSchedule
      nodeClassRef:
        name: gpu-optimized
  limits:
    cpu: "160"
    memory: "640Gi"
  disruption:
    consolidationPolicy: WhenEmpty      # Don't disrupt running inference
    expireAfter: 168h                    # 7 days
```

#### System Nodes (Platform Services)

```yaml
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: system
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand"]
        - key: node.kubernetes.io/instance-type
          operator: In
          values: ["m7i.large", "m7i.xlarge"]
      taints:
        - key: CriticalAddonsOnly
          operator: Exists
          effect: NoSchedule
  limits:
    cpu: "48"
    memory: "192Gi"
```

### EKS Add-ons

| Add-on | Version Policy | Purpose |
|--------|---------------|---------|
| VPC CNI | Latest stable | Pod networking with Security Groups for Pods |
| CoreDNS | Managed | Service discovery |
| kube-proxy | Managed | Network proxy |
| EBS CSI Driver | Latest stable | Persistent volume provisioning |
| EFS CSI Driver | Latest stable | Shared file storage (model artifacts) |
| Pod Identity Agent | Latest | Secure IAM role assumption |

## 3. Database Architecture

### Aurora PostgreSQL

```
┌─────────────────────────────────────────────┐
│              Aurora Cluster                   │
│                                              │
│  ┌──────────────┐    ┌──────────────┐       │
│  │   Writer      │    │   Reader     │       │
│  │   Instance    │◄──►│   Instance   │       │
│  │   (r6g.2xl)   │    │   (r6g.xl)   │       │
│  │   us-east-1a  │    │   us-east-1b │       │
│  └──────────────┘    └──────────────┘       │
│           │                                  │
│           ▼                                  │
│  ┌──────────────────────────────────┐       │
│  │   Aurora Global Database          │       │
│  │   (DR Region: us-west-2)         │       │
│  └──────────────────────────────────┘       │
└─────────────────────────────────────────────┘
```

| Parameter | Dev | Staging | Production |
|-----------|-----|---------|------------|
| Engine | PostgreSQL 15.4 | PostgreSQL 15.4 | PostgreSQL 15.4 |
| Instance Class | db.r6g.large | db.r6g.xlarge | db.r6g.2xlarge |
| Writer Instances | 1 | 1 | 1 |
| Reader Instances | 0 | 1 | 2 |
| Storage | Aurora Standard | Aurora Standard | Aurora I/O Optimized |
| Backup Retention | 7 days | 14 days | 35 days |
| PITR | Enabled | Enabled | Enabled |
| Encryption | AES-256 (KMS) | AES-256 (KMS) | AES-256 (KMS, CMK) |
| Global Database | No | No | Yes (us-west-2) |
| Performance Insights | Disabled | Enabled | Enabled (2 years retention) |

### Schema Isolation Strategy

```sql
-- Each tenant gets a dedicated schema
CREATE SCHEMA tenant_acme;
CREATE SCHEMA tenant_globex;

-- Row-Level Security as defense-in-depth
ALTER TABLE tenant_acme.documents ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON tenant_acme.documents
  USING (tenant_id = current_setting('app.current_tenant')::uuid);

-- Connection pooling via PgBouncer sidecar
-- Each service pod runs PgBouncer in transaction mode
-- Limits connection count to Aurora (max_connections = 5000 on r6g.2xlarge)
```

### ElastiCache Redis

| Parameter | Dev | Staging | Production |
|-----------|-----|---------|------------|
| Engine | Redis 7.1 | Redis 7.1 | Redis 7.1 |
| Node Type | cache.t4g.medium | cache.r7g.large | cache.r7g.xlarge |
| Cluster Mode | Disabled | Enabled (2 shards) | Enabled (4 shards) |
| Replicas per Shard | 0 | 1 | 2 |
| Multi-AZ | No | Yes | Yes |
| Encryption | In-transit | In-transit + at-rest | In-transit + at-rest |
| Backup | Disabled | Daily | Every 6 hours |

## 4. Storage Architecture

### S3 Bucket Strategy

| Bucket | Purpose | Lifecycle | Encryption | Replication |
|--------|---------|-----------|------------|-------------|
| `{env}-app-uploads` | User file uploads | IA after 90d, Glacier after 365d | SSE-KMS (per-tenant CMK) | Cross-region (prod) |
| `{env}-ml-models` | Trained model artifacts | None (keep all versions) | SSE-KMS | Cross-region (prod) |
| `{env}-ml-training-data` | Training datasets | IA after 30d | SSE-KMS | None |
| `{env}-audit-logs` | Immutable audit trail | Glacier after 90d, delete after 7 years | SSE-KMS | Cross-region |
| `{env}-backups` | Database + config backups | Delete after 90d (dev), 365d (prod) | SSE-KMS | Cross-region (prod) |

All buckets:
- Block public access (account-level setting)
- Versioning enabled
- Access logging to dedicated logging bucket
- Object Lock for audit-logs bucket (compliance mode)

## 5. Compute Sizing & Cost Estimates

### Production Environment (Baseline)

| Resource | Specification | Monthly Cost (est.) |
|----------|--------------|-------------------|
| EKS Control Plane | 1 cluster | $73 |
| App Nodes (m7i.xlarge × 6) | 24 vCPU, 96 GiB | $1,800 |
| System Nodes (m7i.large × 3) | 6 vCPU, 24 GiB | $450 |
| GPU Nodes (g5.xlarge × 3) | 12 vCPU, 48 GiB, 3 GPU | $3,000 |
| Aurora Writer (r6g.2xlarge) | 8 vCPU, 64 GiB | $1,400 |
| Aurora Readers (r6g.xlarge × 2) | 8 vCPU, 32 GiB | $1,400 |
| ElastiCache (r7g.xlarge × 12 nodes) | 4 shards, 2 replicas | $2,400 |
| ALB | 1 | $150 |
| S3 (5 TB) | | $115 |
| Data Transfer (2 TB/mo) | | $180 |
| CloudFront (5 TB/mo) | | $425 |
| **Baseline Total** | | **~$11,400/mo** |

**Scaling cost model:** Each additional 100 tenants adds approximately $2,000–3,000/mo (primarily compute and database I/O). GPU costs scale with inference volume, not tenant count.

## 6. Infrastructure as Code

### Tooling

| Tool | Scope | Why |
|------|-------|-----|
| Terraform | AWS infrastructure (VPC, EKS, RDS, S3, IAM) | Mature, multi-cloud escape hatch, strong state management |
| Helm | K8s application deployments | Templating, versioned releases, rollback |
| Kustomize | K8s environment overlays | Patch-based customization without template complexity |
| Argo CD | GitOps reconciliation | Continuous deployment, drift detection, declarative |

### Repository Structure

```
infra/
├── terraform/
│   ├── modules/
│   │   ├── vpc/
│   │   ├── eks/
│   │   ├── rds/
│   │   ├── elasticache/
│   │   ├── s3/
│   │   └── iam/
│   └── environments/
│       ├── dev/
│       ├── staging/
│       └── production/
├── kubernetes/
│   ├── base/                  # Kustomize base manifests
│   ├── overlays/
│   │   ├── dev/
│   │   ├── staging/
│   │   └── production/
│   └── helm-charts/
│       ├── platform-services/
│       └── tenant-provisioner/
└── argo/
    ├── applications/          # Argo CD Application manifests
    └── appsets/               # ApplicationSets for tenant namespaces
```

### Terraform State Management

- Backend: S3 + DynamoDB (state locking)
- State files: one per environment per module (reduce blast radius)
- Access: IAM roles per environment (dev engineers cannot apply to prod)
- Drift detection: weekly `terraform plan` in CI, alert on drift
