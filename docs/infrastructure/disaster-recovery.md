# Disaster Recovery

## 1. RPO/RTO Targets

| Tier | Services | RPO | RTO | Strategy |
|------|----------|-----|-----|----------|
| Tier 1 (Critical) | Auth, Core API, Database | 1 minute | 15 minutes | Multi-AZ active-active, automated failover |
| Tier 2 (Important) | AI Inference, Billing, Notifications | 5 minutes | 30 minutes | Multi-AZ with warm standby |
| Tier 3 (Standard) | Analytics, Batch Processing, Training | 1 hour | 4 hours | Backup + restore, cold standby |

## 2. Failure Domains & Recovery

### AZ Failure (Most Common)

```
Normal Operation:                    AZ-a Failure:
┌─────┐ ┌─────┐ ┌─────┐            ┌─────┐ ┌─────┐
│AZ-a │ │AZ-b │ │AZ-c │            │ ██  │ │AZ-b │ ┌─────┐
│ 33% │ │ 33% │ │ 33% │   ──►      │DEAD │ │ 50% │ │AZ-c │
│traffic│traffic│traffic│            │     │ │traffic│50%  │
└─────┘ └─────┘ └─────┘            └─────┘ └─────┘ └─────┘

Recovery: Automatic (< 1 minute)
- ALB health checks detect unhealthy targets
- Karpenter replaces nodes in healthy AZs
- Aurora automatic failover to reader in another AZ (< 30 seconds)
- Redis automatic failover to replica (< 30 seconds)
```

**Pre-requisites:**
- All services run at least 2 replicas across different AZs
- PodAntiAffinity rules enforce AZ spread
- 50% headroom capacity maintained (survive loss of 1 of 3 AZs)

### Region Failure

```
Primary (us-east-1)                 DR Region (us-west-2)
┌───────────────────┐               ┌───────────────────┐
│ EKS Cluster       │               │ EKS Cluster       │
│ Aurora Writer     │──replication──│ Aurora Reader      │
│ S3 Buckets        │──replication──│ S3 Buckets         │
│ Redis Cluster     │               │ Redis Cluster      │
│ Active            │               │ Warm Standby       │
└───────────────────┘               └───────────────────┘

Failover: Manual decision (< 15 min execution)
1. Promote Aurora Global Database secondary to standalone
2. Update Route 53 DNS (failover routing policy, TTL 60s)
3. Scale up DR EKS cluster (Karpenter provisions nodes)
4. Verify health checks pass
5. Notify customers via status page
```

**DR Infrastructure (Warm Standby):**
- EKS cluster running with minimal node count (2 nodes)
- Aurora Global Database secondary (real-time replication, < 1s lag)
- S3 cross-region replication enabled for critical buckets
- Redis not replicated (rebuilt from Aurora on failover, cache miss acceptable)
- ArgoCD in DR region syncs same Git manifests, scaled down

### Data Corruption / Logical Failure

- Aurora PITR (Point-in-Time Recovery) to any second within retention window
- S3 versioning allows object-level recovery
- Audit log in S3 Object Lock (compliance mode) is immutable
- Application-level soft deletes with 30-day retention before hard delete

## 3. Backup Strategy

| Data | Method | Frequency | Retention | Location |
|------|--------|-----------|-----------|----------|
| Aurora Database | Automated snapshots | Continuous (PITR) | 35 days | Same region + cross-region |
| Aurora Database | Manual snapshots | Weekly | 1 year | Cross-region |
| Redis | RDB snapshots | Every 6 hours | 7 days | S3 (same region) |
| S3 Objects | Versioning | Continuous | 90 days (noncurrent) | Same bucket |
| S3 Critical Data | Cross-region replication | Continuous | Same as source | DR region |
| Kubernetes State | Velero backup | Daily | 30 days | S3 (cross-region) |
| Secrets | AWS Secrets Manager | Versioned (auto) | All versions | Multi-region |
| Terraform State | S3 versioning | On every apply | 90 days | Cross-region |

### Backup Validation

- **Weekly:** Automated restore test of Aurora snapshot to isolated instance; run schema validation queries
- **Monthly:** Full DR drill — restore from backups in DR region, verify application health
- **Quarterly:** Chaos engineering exercise (simulate AZ failure, observe automated recovery)

## 4. Runbook: Region Failover

### Pre-conditions
- [ ] DR region cluster healthy (checked hourly by synthetic monitoring)
- [ ] Aurora Global DB replication lag < 5 seconds
- [ ] S3 replication up to date (CloudWatch metric: ReplicationLatency)
- [ ] DNS TTL reduced to 60s (always, not just during incidents)

### Execution Steps

```
1. DECLARE INCIDENT
   - PagerDuty → Incident Commander on-call
   - Status page → "Investigating" for affected services

2. ASSESS
   - Confirm regional failure (not transient)
   - Check Aurora replication lag (accept data loss if > RPO)
   - Decision: FAILOVER or WAIT

3. FAILOVER (if proceeding)
   a. Aurora: aws rds failover-global-cluster --global-cluster-identifier prod-global
   b. Verify Aurora writer in DR region is accepting writes
   c. Scale Karpenter: update NodePool limits in DR cluster
   d. Verify Argo CD has synced all applications in DR
   e. Run smoke tests against DR endpoints
   f. DNS: Update Route 53 failover record (or health check triggers auto)

4. VALIDATE
   - Synthetic monitoring confirms all endpoints healthy
   - Check error rates in DR region observability stack
   - Verify tenant data accessible (sample 5 tenants)

5. COMMUNICATE
   - Status page → "Identified, failed over to DR region"
   - Customer notification via email (Tier 1 customers)

6. POST-FAILOVER
   - Monitor DR region closely for 24 hours
   - Plan failback when primary region recovers
   - Post-incident review within 48 hours
```

## 5. Chaos Engineering

### Tools
- **AWS Fault Injection Simulator (FIS)** for AWS-level faults
- **Litmus Chaos** for Kubernetes-level faults

### Scheduled Experiments

| Experiment | Frequency | Blast Radius | Expected Outcome |
|-----------|-----------|--------------|------------------|
| Kill random pod | Weekly (automated) | Single pod | Service recovers in < 30s |
| AZ failure simulation | Monthly | 1 AZ (staging) | Traffic reroutes, no customer impact |
| DNS failure | Quarterly | DNS resolution | Cached entries serve, alert fires |
| Database failover | Monthly | Aurora writer | Automatic failover, < 30s downtime |
| Network partition | Quarterly | Service-to-service | Circuit breaker activates, graceful degradation |
| Region failover | Quarterly | Full DR drill (staging) | Validates entire failover runbook |

### Chaos Engineering Principles
1. Always run in staging first
2. Production experiments only during business hours with full team on-call
3. Automated rollback if blast radius exceeds expected bounds
4. Document findings and update runbooks after each experiment
