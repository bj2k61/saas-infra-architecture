# Networking & Service Mesh

## 1. VPC Architecture

### Production VPC Design

```
┌──────────────────────────────────────────────────────────────────┐
│  VPC: 10.0.0.0/16 (65,536 IPs)                                  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  Public Subnets (ALB, NAT Gateway)                         │  │
│  │  10.0.0.0/20 (AZ-a)  10.0.16.0/20 (AZ-b)  10.0.32.0/20 (AZ-c) │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  Private Subnets — Application (EKS Nodes)                 │  │
│  │  10.0.64.0/18 (AZ-a)  10.0.128.0/18 (AZ-b)  10.0.192.0/18 (AZ-c) │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  Isolated Subnets — Data (RDS, ElastiCache)                │  │
│  │  10.0.48.0/20 (AZ-a)  10.0.56.0/20 (AZ-b)  10.0.60.0/20 (AZ-c) │
│  └────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### Subnet Strategy

| Subnet Type | CIDR Range | Routable? | Use |
|-------------|------------|-----------|-----|
| Public | /20 per AZ | Internet via IGW | ALB, NAT Gateway |
| Private (App) | /18 per AZ | Internet via NAT | EKS nodes, pods (large range for pod IPs) |
| Isolated (Data) | /20 per AZ | No internet | RDS, ElastiCache, OpenSearch |

**Why /18 for app subnets:** VPC CNI assigns one ENI IP per pod. With ~50 pods per node and up to 100 nodes, we need ~5,000 pod IPs. /18 gives 16,384 IPs per AZ, providing headroom for scale.

### VPC Endpoints (PrivateLink)

All AWS service access goes through VPC endpoints to avoid NAT Gateway costs and improve security:

| Endpoint | Type | Services |
|----------|------|----------|
| S3 | Gateway | S3 access from pods |
| ECR (api + dkr) | Interface | Container image pulls |
| STS | Interface | IAM role assumption |
| Secrets Manager | Interface | Secret retrieval |
| SQS | Interface | Queue operations |
| CloudWatch Logs | Interface | Log shipping |
| KMS | Interface | Encryption operations |

**Cost impact:** VPC endpoints cost ~$7.50/mo each but save $45/GB on NAT Gateway data processing. At our traffic volume, this saves ~$500/mo.

## 2. DNS Architecture

```
Route 53 (Public Zone: platform.example.com)
├── app.platform.example.com          → CloudFront (A alias)
├── api.platform.example.com          → ALB (A alias)
├── *.tenant.platform.example.com     → ALB (wildcard, per-tenant vanity URLs)
└── status.platform.example.com       → External status page

Route 53 (Private Zone: internal.platform.local)
├── db-writer.internal.platform.local → Aurora writer endpoint
├── db-reader.internal.platform.local → Aurora reader endpoint
├── redis.internal.platform.local     → ElastiCache endpoint
└── *.svc.internal.platform.local     → K8s service discovery
```

### Certificate Management

- **Public:** ACM certificates with DNS validation (auto-renewal)
- **Internal:** Istio CA issues short-lived mTLS certificates (24h TTL, auto-rotated)
- **Database:** RDS certificates from Amazon CA (auto-rotated)

## 3. Service Mesh (Istio)

### Why Istio

| Requirement | How Istio Addresses It |
|-------------|----------------------|
| mTLS between all services | Automatic sidecar injection, PeerAuthentication policy |
| Per-tenant rate limiting | EnvoyFilter + external rate limit service |
| Traffic observability | Automatic metrics, traces, and access logs from sidecars |
| Canary deployments | VirtualService traffic splitting |
| Circuit breaking | DestinationRule outlier detection |
| Retry/timeout policies | VirtualService retry config |

### Istio Configuration

```yaml
# PeerAuthentication: enforce mTLS cluster-wide
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT

---
# DestinationRule: circuit breaker example
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: core-api
spec:
  host: core-api.platform.svc.cluster.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        h2UpgradePolicy: UPGRADE
        maxRequestsPerConnection: 10
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50

---
# VirtualService: canary deployment
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: core-api
spec:
  hosts:
    - core-api.platform.svc.cluster.local
  http:
    - route:
        - destination:
            host: core-api
            subset: stable
          weight: 95
        - destination:
            host: core-api
            subset: canary
          weight: 5
```

### Sidecar Resource Allocation

| Environment | CPU Request | CPU Limit | Memory Request | Memory Limit |
|-------------|------------|-----------|----------------|--------------|
| Dev | 10m | 100m | 64Mi | 128Mi |
| Staging | 50m | 200m | 128Mi | 256Mi |
| Production | 100m | 500m | 128Mi | 512Mi |

## 4. Network Policies

### Default Deny

```yaml
# Deny all ingress/egress by default in tenant namespaces
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

### Allow Patterns

```yaml
# Allow pods to talk to platform services
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-platform-egress
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              name: platform
      ports:
        - protocol: TCP
          port: 443
    - to:  # Allow DNS
        - namespaceSelector:
            matchLabels:
              name: kube-system
      ports:
        - protocol: UDP
          port: 53
```

## 5. Ingress Architecture

```
Internet
    │
    ▼
┌──────────────┐
│   CloudFront │─── Static assets (S3 origin)
│              │─── API requests (ALB origin, cache disabled)
└──────┬───────┘
       │
┌──────▼───────┐
│   AWS WAF    │─── OWASP Core Rule Set
│              │─── Rate limiting: 1000 req/min per IP
│              │─── Geo-blocking (sanctioned countries)
│              │─── Bot control (managed rule group)
└──────┬───────┘
       │
┌──────▼───────┐
│   ALB        │─── TLS termination (ACM cert)
│              │─── Health checks (/healthz)
│              │─── Sticky sessions (disabled — stateless)
└──────┬───────┘
       │
┌──────▼──────────┐
│  Istio Gateway  │─── Host-based routing
│                 │─── Per-tenant rate limits
│                 │─── Request authentication (JWT)
└─────────────────┘
```

## 6. Cross-Account Connectivity

### Transit Gateway

For production, a Transit Gateway connects:
- Production VPC ↔ Shared Services VPC (ECR, central logging)
- Production VPC ↔ Security VPC (GuardDuty, SecurityHub findings)

```
┌──────────┐     ┌──────────────┐     ┌──────────┐
│ Prod VPC │────►│   Transit    │◄────│ Security │
│          │     │   Gateway    │     │   VPC    │
└──────────┘     │              │     └──────────┘
                 │              │
┌──────────┐     │              │
│ Shared   │────►│              │
│ Services │     └──────────────┘
└──────────┘
```
