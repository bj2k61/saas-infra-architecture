# AI Infrastructure

## 1. Overview

The AI subsystem supports three workload types with distinct infrastructure requirements:

| Workload | Latency Target | GPU Requirement | Scaling Model |
|----------|---------------|-----------------|---------------|
| Real-time Inference | < 200ms p99 | Always-on (on-demand) | HPA on queue depth + GPU utilization |
| Batch Inference | < 5 min per batch | Spot-tolerant | Scale-to-zero, Karpenter spot |
| Model Training | Hours–days | Spot (checkpointed) | SageMaker or Ray Train |

## 2. Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    AI Infrastructure                          │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Real-Time Inference (Ray Serve)                         │ │
│  │                                                          │ │
│  │  Request → Redis Queue → Ray Serve Deployment            │ │
│  │                           ├── Model A (2 replicas)       │ │
│  │                           ├── Model B (1 replica)        │ │
│  │                           └── Model C (autoscale 0–4)    │ │
│  │                                                          │ │
│  │  Nodes: g5.xlarge–g5.4xlarge (NVIDIA A10G, 24GB VRAM)  │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Batch Processing (Ray Jobs)                             │ │
│  │                                                          │ │
│  │  SQS → Lambda (trigger) → Ray Job Submission             │ │
│  │                             └── Karpenter scales GPU spot│ │
│  │                             └── Results → S3              │ │
│  │                                                          │ │
│  │  Nodes: g5.xlarge (spot, scale-to-zero)                 │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Model Registry                                          │ │
│  │                                                          │ │
│  │  S3 Bucket (versioned)                                   │ │
│  │  ├── models/model-a/v1.2.3/model.bin                    │ │
│  │  ├── models/model-a/v1.2.3/config.json                  │ │
│  │  └── models/model-a/v1.2.3/metadata.json                │ │
│  │                                                          │ │
│  │  Metadata tracked in Aurora (version, metrics, lineage) │ │
│  └─────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
```

## 3. GPU Node Management

### Karpenter Configuration

```yaml
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: gpu-realtime
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand"]           # Real-time: on-demand only
        - key: node.kubernetes.io/instance-type
          operator: In
          values: ["g5.xlarge", "g5.2xlarge"]
        - key: nvidia.com/gpu
          operator: Exists
      taints:
        - key: nvidia.com/gpu
          value: "true"
          effect: NoSchedule
      nodeClassRef:
        name: gpu-optimized
  limits:
    cpu: "64"
    memory: "256Gi"
  disruption:
    consolidationPolicy: WhenEmpty       # Never disrupt running inference
    expireAfter: 168h

---
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: gpu-batch
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot"]                # Batch: spot instances
        - key: node.kubernetes.io/instance-type
          operator: In
          values: ["g5.xlarge", "g5.2xlarge", "g5.4xlarge"]
        - key: nvidia.com/gpu
          operator: Exists
      taints:
        - key: nvidia.com/gpu
          value: "batch"
          effect: NoSchedule
  limits:
    cpu: "128"
    memory: "512Gi"
  disruption:
    consolidationPolicy: WhenEmpty
    expireAfter: 24h                     # Short-lived batch nodes
```

### GPU Monitoring

| Metric | Source | Alert Threshold |
|--------|--------|----------------|
| GPU Utilization | DCGM Exporter | < 20% for 30 min (waste), > 95% for 10 min (saturation) |
| GPU Memory | DCGM Exporter | > 90% |
| GPU Temperature | DCGM Exporter | > 85°C |
| Inference Latency p99 | Ray Serve metrics | > 200ms |
| Queue Depth | Ray Serve / Redis | > 100 (scale trigger) |
| Model Load Time | Custom metric | > 30s (indicates cold start issue) |

## 4. Ray Serve Deployment

### Architecture

```yaml
apiVersion: ray.io/v1
kind: RayService
metadata:
  name: ai-inference
  namespace: ai-serving
spec:
  serveConfigV2: |
    applications:
      - name: primary-model
        route_prefix: /v1/predict
        import_path: serve_app:deployment
        runtime_env:
          working_dir: "s3://ml-models/primary/v2.1.0/"
          pip:
            - torch==2.2.0
            - transformers==4.38.0
        deployments:
          - name: PrimaryModel
            num_replicas: 2
            max_concurrent_queries: 50
            ray_actor_options:
              num_gpus: 1
              num_cpus: 4
              memory: 16000000000     # 16GB
            autoscaling_config:
              min_replicas: 2
              max_replicas: 8
              target_num_ongoing_requests_per_replica: 10
              upscale_delay_s: 15
              downscale_delay_s: 300

  rayClusterConfig:
    headGroupSpec:
      rayStartParams:
        dashboard-host: "0.0.0.0"
      template:
        spec:
          containers:
            - name: ray-head
              image: rayproject/ray-ml:2.9.0-gpu
              resources:
                limits:
                  cpu: "4"
                  memory: "8Gi"
                requests:
                  cpu: "2"
                  memory: "4Gi"
    workerGroupSpecs:
      - groupName: gpu-workers
        replicas: 2
        minReplicas: 2
        maxReplicas: 8
        template:
          spec:
            tolerations:
              - key: nvidia.com/gpu
                operator: Equal
                value: "true"
                effect: NoSchedule
            containers:
              - name: ray-worker
                image: rayproject/ray-ml:2.9.0-gpu
                resources:
                  limits:
                    cpu: "4"
                    memory: "16Gi"
                    nvidia.com/gpu: "1"
                  requests:
                    cpu: "4"
                    memory: "16Gi"
                    nvidia.com/gpu: "1"
```

## 5. Model Lifecycle

```
Development              Staging                    Production
┌──────────┐     ┌───────────────┐     ┌──────────────────────┐
│ Train    │     │ Shadow Mode   │     │ Canary (5% traffic)  │
│ model    │────►│ (prod traffic │────►│ ─► Full rollout      │
│          │     │  no response) │     │                      │
│ Evaluate │     │               │     │ Rollback trigger:    │
│ offline  │     │ A/B test vs   │     │ latency p99 > 200ms  │
│ metrics  │     │ current model │     │ error rate > 1%      │
└──────────┘     └───────────────┘     └──────────────────────┘
```

### Model Versioning

- Models stored in S3 with semantic versioning
- Metadata (accuracy, latency benchmarks, training params) in Aurora
- Model lineage tracked: training data version → model version → serving version
- Rollback: Argo CD updates Ray Serve config to point to previous model version

## 6. Cost Optimization

| Strategy | Savings | Risk |
|----------|---------|------|
| Spot instances for batch | 60–70% | Job interruption (mitigated by checkpointing) |
| Scale-to-zero for batch GPU | 100% when idle | Cold start latency (30–60s node spin-up) |
| Response caching (Redis) | Reduces GPU calls by 30–40% | Stale responses (TTL-based) |
| Model quantization (INT8) | 2x throughput per GPU | Marginal accuracy loss (~0.5%) |
| Right-sized GPU instances | 20–30% | Must benchmark per model |

### Spot Interruption Handling

```yaml
# Karpenter NodePool for batch already configured with spot
# Ray Jobs configured with checkpointing:
# - Checkpoint every 10 minutes to S3
# - On spot interruption (2-min warning), save checkpoint
# - Job automatically resumes from last checkpoint on new node
```
