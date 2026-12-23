---
title: "[kubernetes] Kubernetes v1.38: Seccomp profiles from OCI registries (alpha)"
url: "https://kubernetes.io/blog/2026/12/22/kubernetes-v1-38-seccomp-profiles-from-oci-registries-alpha/"
source: "devops"
category: "infrastructure"
tags: ["devops", "infrastructure", "cloud", "kubernetes", "kubernetes"]
date: "2026-12-23T00:57:56Z"
metadata:
  {}
---

# [kubernetes] Kubernetes v1.38: Seccomp profiles from OCI registries (alpha)

> Source: devops | Category: infrastructure | 2026-12-23T00:57:56Z

Kubernetes v1.38: Seccomp profiles from OCI registries (alpha)

A  seccomp  profile restricts which system
calls a container can make. Kubernetes v1.38 lets a Pod pull its seccomp profile
from an OCI registry, the same way it pulls its container images. With the
alpha  SecurityProfileOCI 
 feature gate 
enabled, you set the  type  of the
  seccompProfile  
to  OCI  and point  oci.ref  at a profile that you published to a registry. The
container runtime merges the pulled profile with a base profile on the node, so
a profile from a registry can make a workload stricter, but never looser. 
 The feature needs support in the container runtime.  CRI-O 
supports it starting with v1.38, and  containerd 
support is in progress (see
 container runtime support ). 
 Why pull seccomp profiles from a registry?    A  Localhost  seccomp profile has to exist as a file on every node that might
run the Pod. Getting it there means baking it into the node image, copying it
with a privileged DaemonSet, or running the
 Security Profiles Operator 
to sync it. In each case, the profile lives apart from the workload that needs
it. It ships on a different schedule than the application, and on a node that
misses the file, the container cannot start. 
 Registries already solve this problem for images. A profile in a registry sits
next to the application images, gets versioned, can be signed and mirrored with
the same tools, and is pulled with the same credentials. Because the reference
is pinned by digest, the Pod spec names exactly one profile, and that profile
changes only when you change the reference. 
 How it works    A Pod or a container references the profile like this: 
      securityContext  :  
         seccompProfile  :  
         type  :     OCI  
         oci  :  
         ref  :     registry.example.com/profiles/app@sha256:&lt;digest&gt;  
       The  oci.ref  field must name the registry and be pinned by a  sha256 ,
 sha384  or  sha512  digest. The API server rejects tags and references
without a registry. 
 Before the kubelet creates the P
