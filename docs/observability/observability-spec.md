# Observability Specification

## 1. Philosophy

Observability is not monitoring. Monitoring tells you *when* something is wrong. Observability lets you ask *why* — even for failure modes you didn't anticipate. Every service must emit the three pillars (metrics, logs, traces) from day one, using OpenTelemetry as the vendor-neutral collection layer.

## 2. Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│  Application Layer                                                   │
│                                                                      │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐              │
│  │Service A│  │Service B│  │Service C│  │AI Serve │               │
│  │         │  │         │  │         │  │         │               │
│  │ OTel SDK│  │ OTel SDK│  │ OTel SDK│  │ OTel SDK│               │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘               │
│       │            │            │            │                      │
│  ┌────▼────────────▼────────────▼────────────▼────┐                │
│  │        OpenTelemetry Collector (DaemonSet)       │                │
│  │                                                  │                │
│  │  Processors:                                     │                │
│  │  • Batch (reduce cardinality)                    │                │
│  │  • Tenant ID enrichment                          │                │
│  │  • PII redaction                                 │                │
│  │  • Tail-based sampling (traces)                  │                │
│  └──────┬──────────────┬──────────────┬────────────┘                │
│         │              │              │                              │
│    ┌────▼────┐   ┌─────▼─────┐  ┌────▼────┐                       │
│    │Prometheus│   │   Loki    │  │  Tempo  │                       │
│    │(Metrics) │   │  (Logs)   │  │(Traces) │                       │
│    └────┬────┘   └─────┬─────┘  └────┬────┘                       │
│         │              │              │                              │
│    ┌────▼──────────────▼──────────────▼────┐                       │
│    │              Grafana                    │                       │
│    │  • Dashboards (per-service, per-tenant)│                       │
│    │  • Alerting (via Alertmanager)          │                       │
│    │  • Exemplars (metric → trace link)      │                       │
│    └────────────────────────────────────────┘                       │
└─────────────────────────────────────────────────────────────────────┘
```

## 3. Metrics

### Collection: Prometheus + Thanos

| Component | Purpose |
|-----------|---------|
| Prometheus (in-cluster) | Scrape metrics from pods, nodes, and Istio |
| Thanos Sidecar | Upload Prometheus TSDB blocks to S3 |
| Thanos Query | Federated query across environments |
| Thanos Compactor | Downsample historical data |

**Retention:**
- Prometheus (local): 24 hours (fast queries)
- Thanos S3: 13 months (compliance, trend analysis)
- Downsampling: 5m resolution after 30 days, 1h resolution after 90 days

### Key Metrics (RED + USE)

#### Service Metrics (RED Method)

| Metric | Description | Labels |
|--------|------------|--------|
| `http_requests_total` | Request count | method, path, status, tenant_id |
| `http_request_duration_seconds` | Request latency histogram | method, path, tenant_id |
| `http_requests_in_flight` | Concurrent requests | service |
| `grpc_server_handled_total` | gRPC request count | method, code, tenant_id |
| `grpc_server_handling_seconds` | gRPC latency | method, tenant_id |

#### Infrastructure Metrics (USE Method)

| Resource | Utilization | Saturation | Errors |
|----------|------------|------------|--------|
| CPU | `container_cpu_usage_seconds_total` | `container_cpu_cfs_throttled_seconds_total` | - |
| Memory | `container_memory_working_set_bytes` | `container_memory_usage_bytes` / limit | OOMKill events |
| Disk | `node_filesystem_avail_bytes` | `node_disk_io_time_weighted_seconds_total` | `node_disk_io_error_total` |
| Network | `container_network_receive_bytes_total` | `node_network_receive_drop_total` | `node_network_receive_errs_total` |
| GPU | `DCGM_FI_DEV_GPU_UTIL` | `DCGM_FI_DEV_FB_USED` / total | `DCGM_FI_DEV_XID_ERRORS` |

#### Business Metrics

| Metric | Description | Purpose |
|--------|------------|---------|
| `tenant_active_users` | DAU/MAU per tenant | Capacity planning, churn detection |
| `ai_inference_total` | Inference request count | Usage metering, billing |
| `ai_inference_latency_seconds` | Model inference time | SLO tracking |
| `tenant_api_quota_usage` | Percentage of rate limit consumed | Proactive upsell, throttle warning |

### Dashboards

| Dashboard | Audience | Contents |
|-----------|----------|----------|
| Platform Overview | SRE on-call | Service health, error budget, active incidents |
| Per-Service Detail | Service owner | RED metrics, dependencies, deployment markers |
| Per-Tenant Health | Customer Success | Tenant-specific latency, error rates, usage |
| AI Infrastructure | ML team | GPU utilization, model latency, queue depth, cache hit rate |
| Cost | Engineering leadership | Resource usage vs. budget, unit economics |
| Capacity Planning | SRE | Growth trends, resource utilization forecasts |

## 4. Logging

### Collection: OpenTelemetry → Loki

All logs are structured JSON. No unstructured log lines.

```json
{
  "timestamp": "2026-03-23T10:15:30.123Z",
  "level": "ERROR",
  "service": "core-api",
  "trace_id": "abc123def456",
  "span_id": "789ghi",
  "tenant_id": "tenant-acme",
  "message": "Failed to process request",
  "error": "connection refused",
  "http.method": "POST",
  "http.path": "/api/v1/documents",
  "http.status_code": 503,
  "duration_ms": 1523
}
```

### Log Levels

| Level | Use | Volume Target |
|-------|-----|---------------|
| ERROR | Actionable failures requiring investigation | < 0.1% of requests |
| WARN | Degraded state, approaching limits | < 1% of requests |
| INFO | Significant business events (create, update, delete) | Reasonable |
| DEBUG | Detailed diagnostic (disabled in prod by default) | Per-service toggle |

### PII Redaction

The OpenTelemetry Collector processor redacts PII before storage:

```yaml
processors:
  transform:
    log_statements:
      - context: log
        statements:
          # Redact email addresses
          - replace_pattern(body, "[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}", "REDACTED_EMAIL")
          # Redact credit card numbers
          - replace_pattern(body, "\\b\\d{4}[- ]?\\d{4}[- ]?\\d{4}[- ]?\\d{4}\\b", "REDACTED_CC")
          # Redact SSN
          - replace_pattern(body, "\\b\\d{3}-\\d{2}-\\d{4}\\b", "REDACTED_SSN")
```

### Retention

| Log Type | Hot (Loki) | Cold (S3) | Total |
|----------|-----------|-----------|-------|
| Application logs | 14 days | 90 days | 90 days |
| Audit logs | 30 days | 7 years | 7 years |
| Access logs | 7 days | 90 days | 90 days |
| Security logs | 30 days | 1 year | 1 year |

## 5. Distributed Tracing

### Collection: OpenTelemetry → Tempo

Every request gets a trace ID at the ingress gateway. Traces propagate through all services via W3C Trace Context headers.

```
Client Request
  └── Istio Gateway (span: gateway)
       └── API Gateway (span: auth, rate-limit)
            └── Core Service (span: business-logic)
                 ├── Aurora Query (span: db.query, db.statement)
                 ├── Redis Lookup (span: cache.get)
                 └── AI Inference (span: ml.predict)
                      └── Ray Serve (span: model.forward)
```

### Sampling Strategy

| Environment | Strategy | Rate |
|-------------|----------|------|
| Dev | Always sample | 100% |
| Staging | Always sample | 100% |
| Production | Tail-based sampling | See rules below |

**Tail-based sampling rules (OTel Collector):**
1. **Always keep:** Traces with errors (any span status = ERROR)
2. **Always keep:** Traces > 2s duration
3. **Always keep:** Traces from canary deployments
4. **Probabilistic:** 5% of remaining traces
5. **Rate-limited:** Max 100 traces/sec to Tempo

```yaml
processors:
  tail_sampling:
    decision_wait: 10s
    policies:
      - name: errors
        type: status_code
        status_code:
          status_codes: [ERROR]
      - name: slow-requests
        type: latency
        latency:
          threshold_ms: 2000
      - name: canary
        type: string_attribute
        string_attribute:
          key: deployment.canary
          values: ["true"]
      - name: probabilistic
        type: probabilistic
        probabilistic:
          sampling_percentage: 5
```

### Trace-to-Log Correlation

Grafana Tempo is configured with Loki as a log source. Clicking a trace span shows correlated log lines via `trace_id` label matching. Exemplars in Prometheus metrics link directly to representative traces.

## 6. Alerting

### Alert Routing

```
Alert Source → Alertmanager → PagerDuty / Slack / Email
                    │
                    ├── SEV-1/2 → PagerDuty (page on-call)
                    ├── SEV-3   → Slack #alerts-platform
                    └── SEV-4   → Slack #alerts-low (informational)
```

### Critical Alerts

| Alert | Condition | Severity | Action |
|-------|-----------|----------|--------|
| Service Down | 0 healthy pods for > 2 min | SEV-1 | Page on-call |
| Error Rate Spike | > 5% 5xx for 5 min | SEV-1 | Page on-call, check canary |
| Latency Degradation | p99 > 2x baseline for 10 min | SEV-2 | Page on-call |
| Error Budget < 20% | Monthly error budget burning fast | SEV-2 | Slack alert, freeze deploys |
| Database Connection Pool | > 80% utilization for 5 min | SEV-2 | Investigate, scale if needed |
| GPU Saturation | > 95% utilization for 10 min | SEV-2 | Scale GPU nodes |
| DLQ Messages | > 0 messages in dead letter queue | SEV-3 | Investigate failed processing |
| Certificate Expiry | < 14 days to expiry | SEV-3 | Rotate certificate |
| Disk Usage | > 80% on any volume | SEV-3 | Expand or clean up |
| Drift Detected | Terraform plan shows changes | SEV-4 | Investigate, reconcile |

### Alert Quality Rules

1. **Every alert must be actionable.** If there's nothing to do, it's not an alert — it's a log line.
2. **No duplicate alerts.** Group related alerts. One page, not five.
3. **Alert on symptoms, not causes.** Alert on "error rate > 5%", not "pod restarted".
4. **Tune aggressively.** Review alert fatigue monthly. Delete alerts that never fire or always fire.

## 7. SLO Framework

### SLI/SLO Definitions

| Service | SLI | SLO | Error Budget (30 day) |
|---------|-----|-----|----------------------|
| API Gateway | Successful requests (non-5xx) / total requests | 99.9% | 43.2 minutes |
| API Gateway | Request latency p99 < 500ms | 99.5% | 3.6 hours |
| AI Inference | Successful inferences / total requests | 99.5% | 3.6 hours |
| AI Inference | Inference latency p99 < 200ms | 99.0% | 7.2 hours |
| Authentication | Successful auth / total auth requests | 99.99% | 4.3 minutes |
| Database | Availability (connection success) | 99.99% | 4.3 minutes |

### Error Budget Policy

```
Error Budget > 50%:  Normal development velocity. Deploy freely.
Error Budget 20-50%: Cautious. Canary all deployments. Review before merge.
Error Budget < 20%:  Freeze non-critical deployments. Focus on reliability.
Error Budget = 0%:   Full freeze. All hands on reliability improvements.
```

### SLO Burn Rate Alerts

Using the multi-window, multi-burn-rate approach:

| Window | Burn Rate | Consumed Budget | Alert |
|--------|-----------|----------------|-------|
| 5 min + 1 hour | 14.4x | 2% in 1 hour | SEV-1 (page) |
| 30 min + 6 hours | 6x | 5% in 6 hours | SEV-2 (page) |
| 2 hours + 1 day | 3x | 10% in 1 day | SEV-2 (ticket) |
| 6 hours + 3 days | 1x | 10% in 3 days | SEV-3 (warning) |

## 8. Synthetic Monitoring

### Health Checks

| Check | Frequency | From | Timeout |
|-------|-----------|------|---------|
| API health endpoint | 30s | 3 AWS regions | 5s |
| Auth flow (login + token) | 1 min | 2 regions | 10s |
| AI inference (test prompt) | 1 min | 1 region | 30s |
| Full user journey (create → read → update → delete) | 5 min | 1 region | 60s |
| SSL certificate validity | 1 hour | 1 region | 10s |

### Tools
- **AWS Synthetics (CloudWatch Canaries):** Headless Chromium for UI flows
- **Blackbox Exporter:** HTTP/TCP probes from within the cluster
- **Uptime check (external):** Third-party (e.g., Checkly) for outside-in monitoring

## 9. On-Call

### Rotation Structure

```
Primary On-Call (1 week rotation, 3-person team minimum)
  └── Escalation (15 min): Secondary On-Call
       └── Escalation (30 min): Engineering Manager
            └── Escalation (1 hour): VP Engineering
```

### On-Call Expectations
- Acknowledge page within 5 minutes
- Start investigation within 15 minutes
- Communicate status within 30 minutes (status page + Slack)
- Post-incident review within 48 hours for SEV-1/2
