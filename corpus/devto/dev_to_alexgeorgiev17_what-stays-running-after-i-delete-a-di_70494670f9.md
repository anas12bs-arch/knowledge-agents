---
title: "What stays running after I delete a DigitalOcean autoscale pool"
url: "https://dev.to/alexgeorgiev17/what-stays-running-after-i-delete-a-digitalocean-autoscale-pool-4hnk"
source: "devto"
category: "news"
tags: ["devto", "devops", "tech-article"]
date: "2026-12-12T10:09:54Z"
metadata:
  tag: "devops"
---

# What stays running after I delete a DigitalOcean autoscale pool

> Source: devto | Category: news | 2026-12-12T10:09:54Z

I created Droplets directly and through DigitalOcean's Autoscale Pools and timed both to active (25 to 36 seconds either way), then found that deleting a pool with a plain DELETE call leaves its Droplet running.

Reactions: 6
