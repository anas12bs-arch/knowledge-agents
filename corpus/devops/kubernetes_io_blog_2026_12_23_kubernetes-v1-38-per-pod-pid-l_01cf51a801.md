---
title: "[kubernetes] Kubernetes v1.38: Per-Pod PID Limits in Alpha"
url: "https://kubernetes.io/blog/2026/12/23/kubernetes-v1-38-per-pod-pid-limits/"
source: "devops"
category: "infrastructure"
tags: ["devops", "infrastructure", "cloud", "kubernetes", "kubernetes"]
date: "2026-12-24T04:46:26Z"
metadata:
  {}
---

# [kubernetes] Kubernetes v1.38: Per-Pod PID Limits in Alpha

> Source: devops | Category: infrastructure | 2026-12-24T04:46:26Z

Kubernetes v1.38: Per-Pod PID Limits in Alpha

Kubernetes v1.38 introduces an Alpha feature that lets individual Pods set their
own process ID (PID) limits. This builds on the node-level PID limiting that
has been available since Kubernetes 1.14, filling a gap that cluster operators
and application developers have felt as workloads have grown more diverse. 
 The problem: one limit fits all    Kubernetes nodes have a finite number of process IDs to share among all Pods
and system daemons. Since Kubernetes 1.14, cluster administrators can set a
per-pod PID budget through the kubelet's  podPidsLimit  configuration, capping
how many PIDs any single Pod can consume on a node. This protects the node from
runaway processes and fork bombs. 
 The node-level cap works well as a safety ceiling, but it has a limitation: it
applies equally to every Pod on the node. Modern clusters often host a mix of
workloads with very different PID requirements: 
 
  Restricted workloads  such as AI agent sandboxes or single-purpose
microservices that run untrusted code and should be tightly contained. 
  Infrastructure Pods  such as monitoring agents, log collectors, and service
mesh proxies that legitimately need more headroom. 
 
 Raising the node's  podPidsLimit  to accommodate infrastructure Pods also
relaxes the limit for untrusted workloads. Lowering it to contain untrusted
Pods may starve legitimate infrastructure Pods. Without per-pod granularity,
the administrator must choose between safety and functionality. 
 The solution:  spec.resources.limits.pids     Kubernetes v1.38, with the  PerPodPIDLimit  feature gate enabled, lets you set
a PID limit directly on a Pod using  spec.resources.limits.pids . Note that
 pids  is a  limit-only  resource —  spec.resources.requests.pids  is not
supported and is rejected by the API server. 
      apiVersion  :     v1  
        kind  :     Pod  
        metadata  :  
         name  :     agent-sandbox  
        spec  :  
         resources  :  
         limits  :  
         pids  :     &#34;51
