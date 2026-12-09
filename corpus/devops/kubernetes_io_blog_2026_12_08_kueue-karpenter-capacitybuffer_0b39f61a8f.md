---
title: "[kubernetes] Kueue Now Works with Karpenter: Capacity-Aware Admission with CapacityBuffers"
url: "https://kubernetes.io/blog/2026/12/08/kueue-karpenter-capacitybuffers/"
source: "devops"
category: "infrastructure"
tags: ["devops", "infrastructure", "cloud", "kubernetes", "kubernetes"]
date: "2026-12-09T06:53:52Z"
metadata:
  {}
---

# [kubernetes] Kueue Now Works with Karpenter: Capacity-Aware Admission with CapacityBuffers

> Source: devops | Category: infrastructure | 2026-12-09T06:53:52Z

Kueue Now Works with Karpenter: Capacity-Aware Admission with CapacityBuffers

Many teams run batch and AI/ML workloads on clusters that grow and shrink with demand.
 Kueue  decides when those workloads can start,
and an autoscaler such as  Karpenter  adds the nodes they need.
Until now, Kueue could admit a job before Karpenter had the nodes for it, because Kueue had no way to ask Karpenter for capacity and wait until it was ready. 
 Kueue v0.21 adds a  CapacityBuffer admission check , an alpha feature that closes this gap.
Kueue now asks the autoscaler for capacity through the
 CapacityBuffer  API,
which Karpenter supports, and admits a workload only after Karpenter reports that it has room for it. 
 Quota is not capacity    Kueue admits a workload when its ClusterQueue has enough quota for it.
Quota is a budget: it says how much CPU, GPUs, or other resources a team may use, not how many nodes exist right now.
On a cluster that scales with demand, the nodes for that quota may not exist yet.
For example, a team can have quota for 16 GPUs while the cluster has no GPU nodes at all, because they are only added when needed. 
 When Kueue admits such a workload, the job starts and creates its Pods, but there is nowhere to run them yet.
The Pods stay  Pending  until the new nodes are ready, and while they wait, the workload holds quota that other workloads in the queue could have used.
For a distributed training job, whose workers only make progress together, it is worse: the workers that start first sit idle on expensive accelerators until the nodes for the other workers are ready. 
 Kueue already solves this for  Cluster Autoscaler 
with the  ProvisioningRequest admission check :
Kueue asks Cluster Autoscaler for the capacity and admits the workload once it is provisioned.
Karpenter does not implement ProvisioningRequest, so clusters that use Karpenter had no way to make Kueue wait for capacity.
The CapacityBuffer admission check brings the same idea to Karpenter. 
 How it works    A CapacityBuffer asks an autoscaler to keep room in the cluster f
