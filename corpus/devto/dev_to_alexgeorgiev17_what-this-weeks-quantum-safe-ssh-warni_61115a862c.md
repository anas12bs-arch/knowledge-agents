---
title: "What this week's quantum-safe SSH warning means for my own servers"
url: "https://dev.to/alexgeorgiev17/what-this-weeks-quantum-safe-ssh-warning-means-for-my-own-servers-37h9"
source: "devto"
category: "news"
tags: ["devto", "devops", "tech-article"]
date: "2026-12-04T08:58:24Z"
metadata:
  tag: "devops"
---

# What this week's quantum-safe SSH warning means for my own servers

> Source: devto | Category: news | 2026-12-04T08:58:24Z

I checked what my Ubuntu and Debian boxes actually negotiate for SSH key exchange: the newer post-quantum algorithm costs nothing extra under load, the older default one was about 10% slower on average across 24 trials, and locking in the newer one alone would shut out anything older than OpenSSH 9.9.

Reactions: 11
