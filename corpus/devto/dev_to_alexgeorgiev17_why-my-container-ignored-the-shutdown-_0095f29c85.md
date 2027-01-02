---
title: "Why my container ignored the shutdown signal I sent it"
url: "https://dev.to/alexgeorgiev17/why-my-container-ignored-the-shutdown-signal-i-sent-it-5h7i"
source: "devto"
category: "news"
tags: ["devto", "devops", "tech-article"]
date: "2027-01-02T16:34:02Z"
metadata:
  tag: "devops"
---

# Why my container ignored the shutdown signal I sent it

> Source: devto | Category: news | 2027-01-02T16:34:02Z

I sent SIGTERM to a plain Node container and waited 20 seconds with nothing happening. PID 1 has its own rules, and docker stop's 10-second grace period is the only reason this usually goes unnoticed.

Reactions: 5
