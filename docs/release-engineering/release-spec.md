# Release Engineering Specification

## 1. Principles

1. **Every change flows through the same pipeline.** No SSH-and-fix. No kubectl-apply-in-prod. GitOps is the only path to production.
2. **Deployments are boring.** If deploying is stressful, the pipeline has a bug.
3. **Rollback is always faster than forward-fix.** Every deployment must be reversible in under 2 minutes.
4. **Feature flags decouple deploy from release.** Code ships dark; features are enabled deliberately.

## 2. CI/CD Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│  CI Pipeline (GitHub Actions)                                     │
│                                                                   │
│  PR Opened/Updated                                                │
│  ├── Lint + Format Check                                         │
│  ├── Unit Tests (parallel by package)                            │
│  ├── Integration Tests (testcontainers)                          │
│  ├── Security Scans                                              │
│  │   ├── gitleaks (secret detection)                             │
│  │   ├── Trivy (dependency vulnerabilities)                      │
│  │   └── Semgrep (SAST)                                         │
│  ├── Build Container Image                                       │
│  ├── Trivy (container image scan)                                │
│  ├── Generate SBOM (Syft)                                        │
│  └── Sign Image (cosign)                                         │
│                                                                   │
│  Merge to main                                                    │
│  ├── All CI checks above                                         │
│  ├── Push signed image to ECR                                    │
│  ├── Update Helm chart version                                   │
│  └── Commit chart update to GitOps repo → triggers Argo CD      │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│  CD Pipeline (Argo CD — GitOps)                                   │
│                                                                   │
│  GitOps Repo Updated                                              │
│  ├── Argo CD detects drift                                       │
│  ├── Dev: Auto-sync (immediate deploy)                           │
│  ├── Staging: Auto-sync + automated E2E tests                    │
│  └── Production: Manual approval + canary rollout                │
│                                                                   │
│  Production Deployment (Argo Rollouts)                            │
│  ├── Phase 1: Canary 5% traffic (10 min bake)                   │
│  │   └── Automated analysis: error rate, latency, GPU metrics   │
│  ├── Phase 2: Canary 25% traffic (10 min bake)                  │
│  │   └── Automated analysis                                     │
│  ├── Phase 3: Canary 50% traffic (10 min bake)                  │
│  │   └── Automated analysis                                     │
│  ├── Phase 4: Full rollout (100%)                                │
│  └── Auto-rollback if any analysis fails                         │
└──────────────────────────────────────────────────────────────────┘
```

## 3. Branching Strategy

### Trunk-Based Development

```
main (always deployable)
  │
  ├── feature/PROJ-123-new-widget (short-lived, < 2 days)
  │     └── PR → CI → Review → Squash Merge → main
  │
  ├── feature/PROJ-456-ai-model-v2 (behind feature flag)
  │     └── PR → CI → Review → Squash Merge → main (flag off)
  │
  └── hotfix/PROJ-789-auth-bypass
        └── PR → CI → Review → Merge → auto-deploy to staging → manual promote to prod
```

**Why trunk-based:**
- Short-lived branches reduce merge conflicts
- Feature flags handle incomplete work (no long-lived branches)
- Every commit to main is a deployable artifact
- Supports continuous deployment cadence

**Rules:**
- Branch lifetime: < 2 business days
- PRs require 1 approval + CI pass
- Squash merge to maintain clean history
- No direct commits to main (branch protection)

## 4. Deployment Strategy

### Argo Rollouts (Canary)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: core-api
spec:
  replicas: 6
  strategy:
    canary:
      canaryService: core-api-canary
      stableService: core-api-stable
      trafficRouting:
        istio:
          virtualServices:
            - name: core-api
              routes:
                - primary
      steps:
        # Phase 1: 5% canary
        - setWeight: 5
        - pause: { duration: 10m }
        - analysis:
            templates:
              - templateName: success-rate
              - templateName: latency-p99
        # Phase 2: 25% canary
        - setWeight: 25
        - pause: { duration: 10m }
        - analysis:
            templates:
              - templateName: success-rate
              - templateName: latency-p99
        # Phase 3: 50% canary
        - setWeight: 50
        - pause: { duration: 10m }
        - analysis:
            templates:
              - templateName: success-rate
              - templateName: latency-p99
        # Phase 4: Full rollout
        - setWeight: 100

      # Auto-rollback configuration
      abortScaleDownDelaySeconds: 30
      antiAffinity:
        requiredDuringSchedulingIgnoredDuringExecution: {}

---
# Analysis Template: Success Rate
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
spec:
  metrics:
    - name: success-rate
      interval: 60s
      successCondition: result[0] > 0.995    # 99.5% success rate
      failureLimit: 3
      provider:
        prometheus:
          address: http://prometheus.monitoring:9090
          query: |
            sum(rate(http_requests_total{
              service="core-api",
              canary="true",
              status!~"5.."
            }[5m])) /
            sum(rate(http_requests_total{
              service="core-api",
              canary="true"
            }[5m]))

---
# Analysis Template: Latency
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: latency-p99
spec:
  metrics:
    - name: latency-p99
      interval: 60s
      successCondition: result[0] < 0.5      # p99 < 500ms
      failureLimit: 3
      provider:
        prometheus:
          address: http://prometheus.monitoring:9090
          query: |
            histogram_quantile(0.99,
              sum(rate(http_request_duration_seconds_bucket{
                service="core-api",
                canary="true"
              }[5m])) by (le)
            )
```

### Deployment Cadence

| Environment | Trigger | Approval | Strategy |
|-------------|---------|----------|----------|
| Dev | Push to main | Automatic | Rolling update |
| Staging | Push to main (after dev) | Automatic | Canary (fast: 1/50/100%) |
| Production | Staging E2E pass | Manual approval | Canary (5/25/50/100%, 10 min bake) |

### Rollback

```
Automated Rollback (< 2 min):
  Argo Rollouts detects analysis failure → reverts to previous ReplicaSet

Manual Rollback:
  1. argocd app rollback <app-name>     # Argo CD reverts to previous sync
  2. Argo Rollouts shifts 100% traffic to stable
  3. Page on-call if production rollback

Database Rollback:
  - Forward-only migrations (no down migrations)
  - New code must be backward-compatible with old schema
  - Schema changes deploy separately from code (expand-contract pattern)
```

## 5. Database Migration Strategy

### Expand-Contract Pattern

```
Phase 1: EXPAND (deploy migration)
  └── Add new column (nullable), new table, or new index
  └── Old code continues to work (backward compatible)

Phase 2: MIGRATE (deploy new code)
  └── New code writes to both old and new columns
  └── Backfill old data to new column
  └── Old code still works (can rollback)

Phase 3: CONTRACT (deploy cleanup)
  └── Remove old column/code
  └── Only after confirming no rollback needed (1 week bake)
```

**Why:** Decouples schema changes from code deployments. Allows safe rollback at any phase.

### Migration Tooling

- **golang-migrate** or **Flyway** for versioned SQL migrations
- Migrations run as a Kubernetes Job before application deploy (init container pattern)
- Each migration is idempotent (safe to re-run)
- CI validates migration can be applied and rolled back against a test database

## 6. Feature Flags

### Architecture

```
┌────────────┐      ┌──────────────────┐      ┌───────────┐
│ Application│─────►│ Feature Flag SDK │─────►│ LaunchDarkly│
│            │      │ (server-side)    │      │ or Unleash  │
│            │      │                  │      │            │
│            │      │ Local cache      │      │ Streaming  │
│            │      │ (Redis fallback) │      │ updates    │
└────────────┘      └──────────────────┘      └───────────┘
```

### Flag Types

| Type | Lifetime | Example | Cleanup |
|------|----------|---------|---------|
| Release flag | Days–weeks | `enable-new-search-ui` | Remove after 100% rollout + 1 week |
| Ops flag | Permanent | `enable-debug-logging` | Never (operational toggle) |
| Experiment flag | Weeks–months | `experiment-pricing-v2` | Remove after experiment concludes |
| Permission flag | Permanent | `enable-enterprise-sso` | Never (entitlement control) |

### Flag Hygiene

- Every release flag has an expiry date in its metadata
- CI warns on flags older than their expiry
- Monthly review of all flags; stale flags are tickets for removal
- Flags are **per-tenant targetable** (enable for tenant-acme only)

## 7. Artifact Management

### Container Images

```
ECR Repository Structure:
  {account-id}.dkr.ecr.{region}.amazonaws.com/
    ├── platform/core-api
    ├── platform/auth-service
    ├── platform/ai-inference
    ├── platform/notification-service
    └── platform/billing-service

Tagging Strategy:
  :sha-abc1234          # Git commit SHA (primary tag, immutable)
  :v1.2.3               # Semantic version (for releases)
  :main-20260323-abc1234 # Branch + date + SHA (for traceability)

Lifecycle Policy:
  - Keep last 50 tagged images
  - Delete untagged images after 7 days
  - Never delete images referenced by production Argo CD Application
```

### Helm Charts

```
Helm Chart Repository (ECR OCI or ChartMuseum):
  platform-services/
    ├── Chart.yaml (version: 1.2.3)
    ├── values.yaml (defaults)
    ├── values-dev.yaml
    ├── values-staging.yaml
    ├── values-production.yaml
    └── templates/
        ├── deployment.yaml
        ├── service.yaml
        ├── hpa.yaml
        ├── networkpolicy.yaml
        └── rollout.yaml (Argo Rollouts)
```

## 8. Environment Promotion

```
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌──────────────┐
│   Dev   │───►│ Staging │───►│   Prod  │───►│  DR Region   │
│         │    │         │    │ (Canary)│    │ (Warm standby)│
│ Auto    │    │ Auto +  │    │ Manual  │    │ Auto-sync    │
│ deploy  │    │ E2E     │    │ approval│    │ (scaled down)│
└─────────┘    └─────────┘    └─────────┘    └──────────────┘

Promotion Criteria:
  Dev → Staging:  CI passes, image pushed to ECR
  Staging → Prod: E2E tests pass, security scan clean, manual approval
  Prod → DR:      Auto-sync via Argo CD (same manifests, scaled down)
```

## 9. Release Communication

### Automated Release Notes

On each production deploy:
1. GitHub Actions collects commits since last release tag
2. Generates changelog grouped by type (feat/fix/refactor)
3. Posts to `#releases` Slack channel
4. Updates customer-facing changelog (if external features)

### Deploy Freeze Policy

| Event | Freeze Window | Exception |
|-------|---------------|-----------|
| Friday 5pm → Monday 9am | Weekend | SEV-1 hotfix only |
| Holiday eves | 24 hours | SEV-1 hotfix only |
| SOC 2 audit week | Change advisory | Pre-approved changes only |
| Major customer demo | 2 hours before | None |

## 10. CI Performance

### Target Build Times

| Stage | Target | Current Optimization |
|-------|--------|---------------------|
| Lint + Format | < 1 min | Cached, parallel |
| Unit Tests | < 3 min | Parallel by package, test splitting |
| Integration Tests | < 5 min | Testcontainers, parallel |
| Image Build | < 2 min | Docker layer caching, multi-stage builds |
| Security Scans | < 2 min | Parallel scans |
| **Total Pipeline** | **< 10 min** | GitHub Actions larger runners |

### Cost Control

- Self-hosted runners on spot instances for heavy CI workloads
- Docker layer caching via BuildKit + ECR cache
- Test splitting across parallel runners (4-way split)
- Flaky test quarantine (auto-detected, moved to non-blocking suite)
