---
title: "[kubernetes] Kubernetes v1.38: kubectl user preferences (kuberc) are now stable"
url: "https://kubernetes.io/blog/2026/12/21/kubernetes-v1-38-kubectl-kuberc-stable/"
source: "devops"
category: "infrastructure"
tags: ["devops", "infrastructure", "cloud", "kubernetes", "kubernetes"]
date: "2026-12-21T19:29:48Z"
metadata:
  {}
---

# [kubernetes] Kubernetes v1.38: kubectl user preferences (kuberc) are now stable

> Source: devops | Category: infrastructure | 2026-12-21T19:29:48Z

Kubernetes v1.38: kubectl user preferences (kuberc) are now stable

Kubernetes has always been rather strict when it comes to backwards compatibility.
You can read about it in the  version skew policy 
or in the  deprecation policy .
On the one hand, this strong guarantee ensures that our users can always rely on
kubectl's behavior to be consistent across versions. At the same time, this puts
a lot of pressure on the kubectl maintainers to ensure that this statement remains
true. Unfortunately, sometimes this means not being able to introduce breaking
changes, even when they would protect users from unintentional deletions.
 kuberc  solves this by letting each user opt into safer behavior, without breaking
anyone else's scripts. That's why, on behalf of Kubernetes SIG CLI, I'm excited
to announce that kubectl user preferences ( kuberc ) are graduating to stable
in the 1.38 release. 
 The functionality of  kuberc  can be divided into three main categories: 
 
  Aliases  let you create shorter alternatives to built-in kubectl commands,
optionally with preset flags and arguments. 
  Defaults  let you set default values for kubectl flags. 
  Credential plugin policy  controls which credential plugins kubectl may execute. 
 
 How it works    A full description of this functionality is available  in our official documentation ,
but this blog post should give you a quick introduction into the land of customizing
kubectl. 
  kuberc  is a configuration file like any other one you may be familiar with.
By default, it is located in  ~/.kube/kuberc  and is loaded by  kubectl  during
every command invocation. You don't need to create it by hand, run  kubectl kuberc view 
and if the file doesn't exist,  kubectl  offers to generate one: 
  Note: Make sure to use kubectl v1.38 or later. 
  $ kubectl kuberc view
kuberc file not found at /home/user/.kube/kuberc
Would you like to generate a default kuberc file with recommended options? (y/N): y
Updated /home/user/.kube/kuberc
   Answering  y  will create the file with the Kubernetes  recommended def
