---
title: "[kubernetes] Kubernetes v1.38: Reporting Node Drain Progress"
url: "https://kubernetes.io/blog/2026/12/31/kubernetes-v1-38-kubectl-drain-node-conditions/"
source: "devops"
category: "infrastructure"
tags: ["devops", "infrastructure", "cloud", "kubernetes", "kubernetes"]
date: "2027-01-01T01:03:56Z"
metadata:
  {}
---

# [kubernetes] Kubernetes v1.38: Reporting Node Drain Progress

> Source: devops | Category: infrastructure | 2027-01-01T01:03:56Z

Kubernetes v1.38: Reporting Node Drain Progress

When a Kubernetes administrator runs  kubectl drain  on a Node, the operation is
visible through the command's output. There are also signs that the Node is
cordoned and that Pods are being evicted, but there is no clear signal showing
when the command completes or whether a drain is in fact ongoing. Other components
would benefit from knowing whether a Node is currently being drained and whether
its drain criteria have been met. 
 Kubernetes v1.38 adds an alpha capability that lets  kubectl drain  publish that
context through two well-known  Node lifecycle conditions :
 DrainInProgress  and  Drained . This is the next step in
 Specialized Lifecycle Management ,
a broader effort to give cluster administrators and ecosystem components better
tools to manage the Node's lifecycle. 
 A shared signal for Node lifecycle    Kubernetes already exposes several signals about a Node. The  Ready  condition
reports whether the Node is healthy and ready to accept Pods. The
 unschedulable  field and taints influence scheduling and eviction. Pod state
shows what is running or terminating. 
 Those signals are useful, but they do not directly say that an administrator is
draining a Node or that the drain criteria selected by that administrator have
been met. A shared lifecycle signal gives dashboards, maintenance controllers,
and other automation a way to observe that context without reconstructing it
from several resources. 
 Node lifecycle conditions also include conditions for planned maintenance,
active maintenance, and  graceful node shutdown  handling: 
 
 
 
 Condition 
 What it reports 
 
 
 
 
  DrainInProgress  
 The Node is actively being drained according to the selected drain criteria. 
 
 
  Drained  
 The selected drain criteria have been met. 
 
 
  MaintenancePlanned  
 The Node is expected to undergo a change in the future. 
 
 
  MaintenanceInProgress  
 The Node is actively undergoing maintenance. 
 
 
  GracefulNodeShutdownInProgress  
 A graceful shutdown is i
