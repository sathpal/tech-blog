---
title: "FinOps for AKS GPU Node Pools: Stop Burning Money on Idle A100s"
date: 2026-05-28T11:23:22.348839+00:00
excerpt: "GPU nodes cost 10-30x a CPU node. Here's how to actually control that spend on AKS without breaking your ML workloads."
tags: [kubernetes, azure, finops, gpu, aks, cost-optimization]
---
# FinOps for AKS GPU Node Pools: Stop Burning Money on Idle A100s

A single `Standard_NC96ads_A100_v4` node runs about $14/hour in East US. Leave four of them idle over a long weekend and you've just donated roughly $5,000 to Microsoft for the privilege of watching GPU utilization sit at 0%. This post is about not doing that.

GPU FinOps on AKS is not a single knob. It's a combination of right-sizing, scheduling discipline, autoscaling configuration, and visibility. We'll cover all of it with real configuration you can drop into a cluster today.

---

## Why GPU Cost Is Different From CPU Cost

On CPU node pools, over-provisioning is annoying but survivable. On GPU node pools, the math is brutal:

- GPU SKUs are priced for the GPU, not the CPU/RAM attached to it.
- A node in a node pool that has zero pods still pays full compute cost — there is no "paused" state.
- GPU workloads are often bursty: a training job runs for two hours, then the node sits idle waiting for the next run.
- Time-slicing and MIG (Multi-Instance GPU) exist but add operational complexity most teams skip.

The default AKS behavior without tuning is: scale up fast, scale down slowly, and keep at least one node alive. That's expensive.

---

## Step 1: Configure the Cluster Autoscaler Aggressively for GPU Pools

The cluster autoscaler has per-node-pool settings you can tune. The defaults are conservative — sensible for stateful workloads, terrible for GPU economics.

```yaml
# cluster-autoscaler-profile patch via az CLI
# Apply this to your AKS cluster, not a node pool directly
az aks update \
  --resource-group rg-ml-prod \
  --name aks-ml-prod \
  --cluster-autoscaler-profile \
    scale-down-delay-after-add=5m \
    scale-down-unneeded-time=5m \
    scale-down-unready-time=10m \
    skip-nodes-with-system-pods=false \
    scan-interval=30s
```

Key parameters explained:

- `scale-down-delay-after-add`: Default is 10 minutes. Drop it to 5 for GPU pools — you want nodes gone fast after a job finishes.
- `scale-down-unneeded-time`: How long a node must be unneeded before removal. 5 minutes is reasonable for batch workloads.
- `scan-interval`: How often the autoscaler evaluates the cluster. 30 seconds means faster scale-down detection.

**Critical caveat**: These are cluster-wide settings, not per-node-pool. If you have stateful CPU workloads on the same cluster, aggressive scale-down can cause disruption. Isolate GPU workloads to dedicated clusters if your budget justifies it — the operational overhead pays off at scale.

---

## Step 2: Set min-count=0 on GPU Node Pools

This is the single highest-impact change most teams haven't made.

```bash
az aks nodepool update \
  --resource-group rg-ml-prod \
  --cluster-name aks-ml-prod \
  --name gpunodepool \
  --min-count 0 \
  --max-count 8
```

With `min-count=0`, when no GPU workloads are running, the node pool scales to zero. You pay nothing. The tradeoff is cold-start latency: spinning up a GPU node takes 5-10 minutes depending on SKU and image pull time. For interactive workloads, this is painful. For batch training jobs submitted via a queue, it's fine.

If you run Jupyter notebooks or other interactive sessions, keep a small `min-count=1` pool on a cheaper GPU SKU (e.g., `Standard_NC4as_T4_v3`) and reserve the A100s for batch.

---

## Step 3: Use Node Pool Taints to Prevent CPU Workload Drift

Without taints, the scheduler may place CPU-only workloads on GPU nodes when CPU nodes are full. You pay GPU prices for a pod that never touches a GPU.

```yaml
# Node pool created with a taint
az aks nodepool add \
  --resource-group rg-ml-prod \
  --cluster-name aks-ml-prod \
  --name gpunodepool \
  --node-vm-size Standard_NC96ads_A100_v4 \
  --node-taints sku=gpu:NoSchedule \
  --node-count 0 \
  --min-count 0 \
  --max-count 8 \
  --enable-cluster-autoscaler
```

Then in your GPU workload manifests, add the matching toleration and a node selector:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: training-job
spec:
  template:
    spec:
      tolerations:
        - key: "sku"
          operator: "Equal"
          value: "gpu"
          effect: "NoSchedule"
      nodeSelector:
        accelerator: nvidia
      containers:
        - name: trainer
          image: "your-registry/your-trainer:latest" # NEEDS_VALIDATION: pin your actual image digest
          resources:
            limits:
              nvidia.com/gpu: 1
      restartPolicy: Never
```

The `nvidia.com/gpu` resource request is what triggers the cluster autoscaler to scale up a GPU node pool when the pod is pending.

---

## Step 4: Enforce GPU Resource Requests with a LimitRange

Without a `LimitRange`, a developer can submit a pod to a GPU namespace without declaring GPU limits. The pod lands on a GPU node, the GPU sits idle, and nobody notices.

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: gpu-limits
  namespace: ml-training
spec:
  limits:
    - type: Container
      default:
        nvidia.com/gpu: "1"
      defaultRequest:
        nvidia.com/gpu: "1"
      max:
        nvidia.com/gpu: "8"
      min:
        nvidia.com/gpu: "1"
```

This ensures every container in `ml-training` requests at least one GPU, which:
1. Makes resource accounting accurate in your cost dashboards.
2. Prevents GPU nodes from appearing "utilized" with zero actual GPU work.
3. Ensures the autoscaler counts GPU demand correctly.

---

## Step 5: Measure Actual GPU Utilization, Not Node Utilization

Standard AKS/Azure Monitor metrics report CPU and memory utilization per node. A GPU node at 95% CPU can have GPU utilization at 0% if your training loop has a bad data loading bottleneck. You need DCGM metrics.

Deploy the NVIDIA DCGM Exporter and scrape it with Prometheus (or Azure Managed Prometheus):

```bash
# Add the NVIDIA GPU operator Helm repo
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
helm repo update

# Install DCGM exporter on your GPU node pool
# Target only GPU nodes via nodeSelector
helm install dcgm-exporter nvidia/dcgm-exporter \
  --namespace monitoring \
  --set nodeSelector."accelerator"=nvidia
```

Key metrics to watch in Grafana:

- `DCGM_FI_DEV_GPU_UTIL`: GPU SM utilization percentage. Below 30% consistently means your job is bottlenecked elsewhere or idle.
- `DCGM_FI_DEV_MEM_COPY_UTIL`: Memory bandwidth utilization.
- `DCGM_FI_DEV_POWER_USAGE`: Actual power draw. An idle A100 at 60W vs. active at 400W is an immediate cost signal.

If `DCGM_FI_DEV_GPU_UTIL` averages below 40% across your jobs, you have a code optimization problem, not a scaling problem. Throwing more nodes at inefficient training code is the most expensive mistake in ML infrastructure.

---

## Step 6: Use Spot Instances for Fault-Tolerant Workloads

AKS supports spot node pools. Spot GPU nodes can be 60-80% cheaper than on-demand. The catch: they can be evicted with 30 seconds notice.

```bash
az aks nodepool add \
  --resource-group rg-ml-prod \
  --cluster-name aks-ml-prod \
  --name gpuspotpool \
  --node-vm-size Standard_NC6s_v3 \
  --priority Spot \
  --eviction-policy Delete \
  --spot-max-price -1 \
  --node-count 0 \
  --min-count 0 \
  --max-count 16 \
  --enable-cluster-autoscaler
```

`--spot-max-price -1` means pay up to on-demand price — you get eviction behavior without a hard price ceiling that might prevent scheduling during capacity crunches.

Spot works well for:
- Checkpoint-friendly training jobs (PyTorch's fault-tolerant training, Elastic Horovod).
- Hyperparameter sweep jobs where individual trial loss is acceptable.
- Data preprocessing pipelines.

Spot does **not** work for:
- Multi-node distributed training without checkpointing.
- Any job where a mid-run eviction means restarting from scratch and the job takes 10+ hours.

---

## The Concrete Checklist

1. Set `min-count=0` on all GPU node pools used for batch workloads.
2. Tune cluster autoscaler `scale-down-unneeded-time` to 5 minutes.
3. Add `sku=gpu:NoSchedule` taints to GPU node pools.
4. Deploy DCGM exporter and build a GPU utilization dashboard before your next planning cycle.
5. Create a `LimitRange` in every GPU-capable namespace.
6. Evaluate spot node pools for any checkpoint-enabled training pipeline.
7. Set up Azure Cost Management budget alerts scoped to the GPU node pool resource group. Not glamorous. Non-negotiable.

---

## What This Doesn't Cover

MIG partitioning (splitting an A100 into smaller GPU slices), GPU time-slicing via the NVIDIA device plugin, and multi-cluster scheduling are all real tools with real tradeoffs. They add complexity that only pays off at high utilization and job density. Get the basics above working first — most teams recover 30-50% of GPU spend just from `min-count=0` and DCGM visibility.

Measure before you optimize. The cluster autoscaler logs and DCGM metrics together tell you where the money is going. Everything else is guessing.