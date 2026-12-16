---
title: "[kubernetes] Joint Statement on sorona.xyz and Vulnerability Disclosures"
url: "https://kubernetes.io/blog/2026/12/15/sorona-statement/"
source: "devops"
category: "infrastructure"
tags: ["devops", "infrastructure", "cloud", "kubernetes", "kubernetes"]
date: "2026-12-16T07:53:49Z"
metadata:
  {}
---

# [kubernetes] Joint Statement on sorona.xyz and Vulnerability Disclosures

> Source: devops | Category: infrastructure | 2026-12-16T07:53:49Z

Joint Statement on sorona.xyz and Vulnerability Disclosures

What Happened    On December 10, we learned that a website called sorona.xyz was presenting itself as a channel for the disclosure of Kubernetes and etcd vulnerabilities and providing a bug bounty for those vulnerabilities. They were subsequently contacted and asked to delist both. 
 The only authorized avenues for reporting a vulnerability in Kubernetes are via email to the  Security Response Committee  or through  HackerOne . The only authorized avenue for reporting a vulnerability in etcd is via the  Security Vulnerability Reporting form  on GitHub. The  Security Response Committee  is the only CVE Numbering Authority (CNA) for both projects. 
 The Problem    The fundamental problem with Sorona’s program is lack of consent. To help someone, they have to want your help and participate with you in whatever you are doing. “Helping” someone without their consent is not helpful; it’s causing a problem. 
 Project maintainers were not contacted by sorona.xyz prior to inclusion in their program. Furthermore, their  terms  include provisions that are not standard in the process of a security disclosure: 
 “For each Live Submission, you grant Sorona and its partners a worldwide, irrevocable, perpetual, non-exclusive, transferable, sublicensable, royalty-free license to use, reproduce, modify, create derivative works of, display, disclose, distribute, sublicense, and sell the Submission and any derivatives, for any purpose and without attribution or further compensation beyond any bounty actually paid. Submissions are not confidential to you, and we may share and sell them to third parties, including affected vendors, customers, and intelligence partners.” 
 By their own terms, it is entirely possible that a report made to sorona.xyz may be packaged up and sold to anyone, bad actors included. The reporter has no awareness of or control over the use of a disclosure after submission, nor the ability to publicly disclose themselves after a period of time. Vulnerabilities may
