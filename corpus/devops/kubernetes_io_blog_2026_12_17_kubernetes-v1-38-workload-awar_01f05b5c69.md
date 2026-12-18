---
title: "[kubernetes] Kubernetes v1.38: Workload-Aware Scheduling Core Is Now Beta"
url: "https://kubernetes.io/blog/2026/12/17/kubernetes-v1-38-workload-aware-scheduling/"
source: "devops"
category: "infrastructure"
tags: ["devops", "infrastructure", "cloud", "kubernetes", "kubernetes"]
date: "2026-12-18T07:03:41Z"
metadata:
  {}
---

# [kubernetes] Kubernetes v1.38: Workload-Aware Scheduling Core Is Now Beta

> Source: devops | Category: infrastructure | 2026-12-18T07:03:41Z

Kubernetes v1.38: Workload-Aware Scheduling Core Is Now Beta

AI/ML training, batch processing and other distributed workloads need the scheduler
to treat a group of Pods as one unit:
place all of it or none of it, keep it close together on the network,
and preempt it as a whole rather than Pod by Pod.
Since Kubernetes v1.35, the Workload-Aware Scheduling (WAS) effort has been building
these capabilities into  kube-scheduler , one release at a time. 
 In Kubernetes v1.38, topology-aware scheduling and the CompositePodGroup API graduate to Beta.
They join gang scheduling and workload-aware preemption, which got there in v1.37,
so for the first time the entire WAS core is in Beta.
Workload controllers get a common language for these features, too:
the building blocks they embed in their own APIs graduate alongside the core,
so gang scheduling or a topology constraint looks the same on a Job, a Deployment,
or any other workload whose controller adopts them.
The Job integration built on them is Beta, and the Deployment integration debuts in Alpha. 
 This release is less about new concepts and more about making the existing ones dependable.
 kube-apiserver  and  kube-scheduler  now enforce the same consistency rules at every level of a workload,
scheduling failures are reported on the objects you would check first,
preemption prefers cheaper victims,
and topology-aware scheduling stays fast in large clusters because it no longer evaluates every possible placement. 
 Workload-aware scheduling in v1.38 at a glance    
 
 
 Area 
 KEP 
 Stage in v1.38 
 Feature gate 
 Change since v1.37 
 
 
 
 
  Gang scheduling, Workload and PodGroup APIs  
  KEP-4671  
 Beta 
  GenericWorkload  
 Stays in Beta 
 
 
  Workload-aware preemption  
  KEP-5710  
 Beta 
  GenericWorkload  
 Stays in Beta; the PodGroup  preemptionPolicy  field joins the Beta 
 
 
  Topology-aware scheduling  
  KEP-5732  
 Beta 
  TopologyAwareWorkloadScheduling  
 Graduates from Alpha 
 
 
  CompositePodGroup API  
  KEP-6012  
 Beta 
  CompositePodGroup  
 Graduates f
