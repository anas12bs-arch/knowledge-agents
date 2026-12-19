---
title: "[kubernetes] Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files"
url: "https://kubernetes.io/blog/2026/12/18/kubernetes-v1-38-atomic-write-volume-user-fields-beta/"
source: "devops"
category: "infrastructure"
tags: ["devops", "infrastructure", "cloud", "kubernetes", "kubernetes"]
date: "2026-12-19T01:18:44Z"
metadata:
  {}
---

# [kubernetes] Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files

> Source: devops | Category: infrastructure | 2026-12-19T01:18:44Z

Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files

With the recent release Kubernetes v1.38, file user ownership (UID) fields for  configMap ,  secret ,  downwardAPI 
and  projected  volumes were promoted to beta. 
 This feature is enabled by default via the  AtomicWriteVolumeUserFields  feature gate. 
 The problem    Many popular software requires strict file ownerships, such as MongoDB replica set
 key files  and SSHD  host keys . The existing implementation
creates files owned by root and therefore not satisfying such ownership requirements.
A known workaround involves running  initContainers  as root to perform  chown . 
 However, this workaround is not feasible in clusters that enforce Pods to meet the   restricted   Pod Security Standard.
Requiring that Pods meet the restricted standard means that all of their containers, even init containers and sidecars,
must run as non-root and drop all capabilities, therefore rendering the workaround impossible. 
 Even in less hardened clusters, this init containers workaround still adds unnecessary friction and maintenance overhead. 
 How it works    When  defaultUser  is specified at the volume level, it sets the owner UID for all its data files at creation time.
At the item level, the  user  field controls owner UID of an individual file and takes precedence over  defaultUser . 
 The following example demonstrates how the file owner UIDs are determined by the new user fields. 
      apiVersion  :     v1  
        kind  :     Pod  
        metadata  :  
         name  :     volume-user-fields-example  
        spec  :  
         containers  :  
        -  name  :     test  
         image  :     busybox:1.28  
         command  :     [  &#39;sh&#39;  ,     &#39;-c&#39;  ,     &#39;echo &#34;The app is running!&#34; &amp;&amp; tail -f /dev/null&#39;  ]  
         volumeMounts  :  
        -  name  :     vol-a  
         mountPath  :     /mnt/volA  
        -  name  :     vol-b  
         mountPath  :     /mnt/volB  
        -  name  :     vol-c  
         mountPath  :
