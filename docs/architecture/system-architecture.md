# System Architecture

## 1. Overview

The platform is a multi-tenant B2B SaaS application with integrated AI capabilities. It provides enterprise customers with a web application backed by microservices, a real-time AI inference pipeline, and a data platform for analytics and model training.

## 2. High-Level Architecture

```
                                    ┌─────────────┐
                                    │  CloudFront  │
                                    │   (CDN)      │
                                    └──────┬───────┘
                                           │
                                    ┌──────▼───────┐
                                    │   WAF / DDoS │
                                    │  Shield Adv  │
                                    └──────┬───────┘
                                           │
                              ┌────────────▼────────────┐
                              │   ALB (Ingress Gateway)  │
                              │   + ACM TLS Termination  │
                              └────────────┬─────────────┘
                                           │
                    ┌──────────────────────┼──────────────────────┐
                    │                      │                      │
             ┌──────▼──────┐      ┌───────▼───────┐     ┌───────▼───────┐
             │  Frontend   │      │   API Gateway  │     │  WebSocket    │
             │  (Next.js   │      │   Service      │     │  Gateway      │
             │   SSR/SPA)  │      │                │     │  (Real-time)  │
             └─────────────┘      └───────┬────────┘     └───────┬───────┘
                                          │                      │
                         ┌────────────────┼──────────────────────┤
                         │                │                      │
                  ┌──────▼──────┐  ┌──────▼──────┐  ┌───────────▼────────┐
                  │  Auth       │  │  Core App    │  │  AI Inference      │
                  │  Service    │  │  Services    │  │  Service           │
                  │  (OIDC/SAML)│  │              │  │  (Ray Serve)       │
                  └──────┬──────┘  └──────┬───────┘  └───────────┬────────┘
                         │                │                      │
              ┌──────────┼────────────────┼──────────────────────┤
              │          │                │                      │
       ┌──────▼──┐  ┌───▼────┐   ┌──────▼──────┐   ┌──────────▼─────────┐
       │ Aurora  │  │ Redis  │   │  S3          │   │  SQS / EventBridge │
       │ PG     │  │ Cluster│   │  (Objects +  │   │  (Async Events)    │
       │(Multi-AZ)│ │(Multi-AZ)│ │   Models)    │   │                    │
       └─────────┘  └────────┘   └─────────────┘   └────────────────────┘
```

## 3. Component Breakdown

### 3.1 Edge Layer

| Component | Technology | Purpose |
|-----------|------------|---------|
| CDN | CloudFront | Static asset delivery, geographic distribution, DDoS absorption |
| WAF | AWS WAF v2 | OWASP Top 10 rule sets, rate limiting, geo-blocking, bot detection |
| DDoS Protection | AWS Shield Advanced | L3/L4/L7 DDoS mitigation with 24/7 DRT support |
| TLS | ACM | Automated certificate provisioning and rotation |

### 3.2 Ingress Layer

| Component | Technology | Purpose |
|-----------|------------|---------|
| Load Balancer | ALB via AWS LB Controller | L7 routing, health checks, connection draining |
| Ingress Gateway | Istio Gateway | Traffic routing, TLS origination, rate limiting per tenant |
| API Gateway | Custom service (Go) | Authentication, authorization, rate limiting, request validation |

### 3.3 Application Services

All services run as containerized workloads on EKS. Communication between services uses gRPC (internal) and REST/GraphQL (external-facing).

| Service | Responsibility | Scaling Model |
|---------|---------------|---------------|
| Auth Service | SSO (SAML/OIDC), JWT issuance, RBAC | HPA on CPU (low resource) |
| Tenant Service | Tenant provisioning, configuration, feature flags | HPA on CPU |
| Core API | Business logic, CRUD operations | HPA on request rate |
| AI Inference | Real-time model inference (Ray Serve) | Custom metrics (queue depth, GPU utilization) |
| AI Pipeline | Batch processing, model training orchestration | Karpenter (scale-to-zero GPU) |
| Notification | Email, Slack, webhook delivery | HPA on SQS queue depth |
| Billing | Usage metering, Stripe integration | HPA on CPU |
| Audit | Immutable audit log ingestion | HPA on event throughput |

### 3.4 Data Layer

| Store | Technology | Use Case | HA Strategy |
|-------|------------|----------|-------------|
| Primary Database | Aurora PostgreSQL 15 | Transactional data, tenant metadata | Multi-AZ, automated failover (<30s) |
| Cache | ElastiCache Redis 7 (cluster mode) | Session state, hot data, rate limit counters | Multi-AZ with automatic failover |
| Object Storage | S3 | File uploads, ML models, backups | Cross-region replication for DR |
| Search | OpenSearch | Full-text search, log analytics | 3-node cluster, dedicated masters |
| Queue | SQS + EventBridge | Async processing, event-driven workflows | Managed (inherently HA) |
| Vector Store | pgvector (Aurora) | AI embeddings, similarity search | Shares Aurora HA |

### 3.5 AI-Specific Components

```
┌─────────────────────────────────────────────────────────┐
│                   AI Inference Pipeline                   │
│                                                          │
│  Request ──► Queue ──► Ray Serve ──► Response Cache      │
│                          │                               │
│                    ┌─────▼─────┐                         │
│                    │  Model    │                         │
│                    │  Registry │                         │
│                    │  (S3)     │                         │
│                    └───────────┘                         │
│                                                          │
│  Batch ──► SQS ──► Ray Jobs ──► S3 (Results)            │
│                                                          │
│  Training ──► SageMaker / Ray Train ──► Model Registry  │
└─────────────────────────────────────────────────────────┘
```

## 4. Multi-Tenancy Architecture

### Isolation Model: Namespace-per-Tenant

Each enterprise tenant receives:
- Dedicated Kubernetes namespace
- NetworkPolicy restricting cross-namespace traffic
- Resource quotas (CPU, memory, storage)
- Dedicated database schema (shared Aurora cluster, schema-level isolation)
- Tenant-specific encryption keys (KMS)

```
┌──────────────────────────────────────────────┐
│  EKS Cluster                                  │
│                                               │
│  ┌─────────────┐  ┌─────────────┐            │
│  │ ns: tenant-a│  │ ns: tenant-b│  ...       │
│  │             │  │             │            │
│  │ • App pods  │  │ • App pods  │            │
│  │ • NetPol    │  │ • NetPol    │            │
│  │ • Quotas    │  │ • Quotas    │            │
│  └─────────────┘  └─────────────┘            │
│                                               │
│  ┌─────────────────────────────────────────┐ │
│  │ ns: platform (shared services)           │ │
│  │ • Ingress  • Auth  • Billing  • Observ. │ │
│  └─────────────────────────────────────────┘ │
└──────────────────────────────────────────────┘
```

**Why namespace-per-tenant over cluster-per-tenant:**
- Cost-effective at 10–500 tenants (cluster-per-tenant is 10x more expensive)
- Faster provisioning (seconds vs. 15+ minutes for new cluster)
- Shared observability stack reduces operational overhead
- NetworkPolicy + RBAC + OPA provides sufficient isolation for most enterprise requirements
- Upgrade path: largest tenants can be migrated to dedicated clusters if needed

**Trade-offs acknowledged:**
- Noisy neighbor risk (mitigated by resource quotas and priority classes)
- Blast radius is wider than dedicated clusters (mitigated by PodDisruptionBudgets and node affinity)
- Some compliance regimes (FedRAMP High, certain HIPAA) may require physical isolation

## 5. Request Flow

### Synchronous (API Request)

```
Client → CloudFront → WAF → ALB → Istio Gateway → API Gateway Service
  → Auth middleware (JWT validation, tenant resolution)
  → Rate limiter (per-tenant, per-endpoint)
  → Core Service (business logic)
  → Aurora PostgreSQL (tenant-scoped query via RLS)
  → Response
```

### AI Inference Request

```
Client → API Gateway → Auth + Rate Limit
  → AI Inference Service (Ray Serve)
    → Check response cache (Redis)
    → If miss: load model, run inference
    → Cache result, return response
  → Usage metering event → SQS → Billing Service
```

### Asynchronous (Event-Driven)

```
Service A → EventBridge (publish event)
  → SQS (fan-out to subscribers)
  → Service B, C, D (consume and process)
  → Dead Letter Queue (failed messages after 3 retries)
  → Alert on DLQ depth > 0
```

## 6. Cross-Cutting Concerns

| Concern | Implementation |
|---------|---------------|
| Authentication | OIDC/SAML via Auth Service; JWT tokens with short TTL (15 min) + refresh tokens |
| Authorization | RBAC with per-tenant roles; OPA for fine-grained policy decisions |
| Rate Limiting | Istio + Redis-backed per-tenant limits; burst allowance with token bucket |
| Encryption | TLS 1.3 in transit (mTLS between services); AES-256 at rest (KMS per-tenant keys) |
| Audit Logging | Every state mutation emits an audit event; immutable append-only log in S3 + OpenSearch |
| Feature Flags | LaunchDarkly (or self-hosted Unleash); per-tenant feature targeting |
