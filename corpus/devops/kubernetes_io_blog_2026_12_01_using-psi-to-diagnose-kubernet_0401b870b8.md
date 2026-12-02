---
title: "[kubernetes] Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention"
url: "https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/"
source: "devops"
category: "infrastructure"
tags: ["devops", "infrastructure", "cloud", "kubernetes", "kubernetes"]
date: "2026-12-02T14:01:22Z"
metadata:
  {}
---

# [kubernetes] Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention

> Source: devops | Category: infrastructure | 2026-12-02T14:01:22Z

Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention

I work on latency-sensitive AI inference services, where understanding why
requests slow down matters. CPU utilization is one of the first things I check
when investigating performance issues. But it doesn't tell me whether workloads
are waiting for CPU time. 
 That distinction made me interested in Linux Pressure Stall Information (PSI).
A node can be fully utilized with two tasks running on two CPUs, or with six
tasks competing for those same CPUs. CPU utilization looks similar in both
cases, but the amount of waiting can be very different. 
 PSI measures that waiting. Kubernetes exposes PSI through the kubelet, and the
metrics are
 stable from Kubernetes v1.36 . 
 I wanted to see the difference for myself, so I ran the same workload in two
configurations on a Kubernetes node restricted to two CPUs. In both runs,
 kubectl top  showed the node using 2001m of CPU, meaning both CPUs were fully
busy. But CPU pressure was 0.33% in the first run and 99.63% in the second. 
 What CPU pressure means    CPU PSI measures how much of the time at least one task was ready to run but
waiting for CPU. This is reported as  some . An  avg10  of 25% means that, over
roughly the last 10 seconds, at least one task was waiting about a quarter of
the time. 
 The kernel reports  some  as averages over the last 10, 60, and 300 seconds
( avg10 ,  avg60 ,  avg300 ). I use  avg10 , because it reacts quickly when the
workload changes. PSI also reports  full , the share of time when all tasks
were waiting at once; I don't use it here. 
 The kubelet Summary API shows CPU usage and PSI together, for the node and for
each pod and container: 
     kubectl get --raw  &#34;/api/v1/nodes/&lt;node-name&gt;/proxy/stats/summary&#34;   \
         |  jq  &#39;{cores: (.node.cpu.usageNanoCores / 1e9), psi: .node.cpu.psi}&#39; 
      Per-pod values are under  .pods[].cpu.psi . If you use Prometheus, the
kubelet's  /metrics/cadvisor  endpoint has the same signal per container, as
 container_pressure_cpu_wa
