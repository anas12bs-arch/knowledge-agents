---
title: "[kubernetes] Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations"
url: "https://kubernetes.io/blog/2026/12/29/kubernetes-v1-38-api-server-write-throughput/"
source: "devops"
category: "infrastructure"
tags: ["devops", "infrastructure", "cloud", "kubernetes", "kubernetes"]
date: "2026-12-30T03:52:03Z"
metadata:
  {}
---

# [kubernetes] Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations

> Source: devops | Category: infrastructure | 2026-12-30T03:52:03Z

Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations

Whenever a large Kubernetes cluster slows down,   etcd   usually takes the blame. This however has not been the case for many years as Kubernetes  stopped requesting multi-gigabyte unpaginated reads  from  etcd . Closing this gap exposed a very different bottleneck. With enough disk performance headroom,  etcd  is able to sustain very large clusters, while  kube-apiserver  hits a hard Go garbage collection wall. Updating an object in Kubernetes requires decoding, converting, merging, and encoding the whole object, allocating up to 150× more bytes than the original object size. As a result, even a small update to Pod status can require  kube-apiserver  to allocate megabytes of data. In large clusters, this easily pushes Go's garbage collector against a contention ceiling and overloads the control plane during traffic bursts. 
 Kubernetes v1.38 begins a community-wide push across SIG API Machinery and SIG Scalability to measure and cut allocations on every request path. Since last release, contributors reduced overall per-request bytes allocated by 30%, with  update  and  patch  allocations down 40% and  watch  allocations down 73%. Write throughput scaled in direct proportion without changing  etcd , lifting the healthy write ceiling of Pod objects 2.7× from 1,800 QPS to 4,800 QPS while cutting API server CPU at 1,000 QPS by 54%. Those write-path gains also unlocked the next resource-size scalability milestones, enabling Kubernetes to push 5,000-node scale tests to 4.5 GB of total Pod resources in v1.38, triple the 1.5 GB footprint in v1.37. 
 Propagating tiny changes through a whole-object API    Most work in a running Kubernetes cluster is propagating small incremental changes, such as a scheduler setting  spec.nodeName  or a kubelet updating a container status condition. Because Kubernetes was designed around reconciling desired and observed state, it almost always propagates the whole object. Even a tiny Pod status patch forces  kube-apiserver  to decode, merge
