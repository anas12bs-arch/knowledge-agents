---
title: "Checking whether my sortable UUIDs actually stayed sorted in Postgres"
url: "https://dev.to/alexgeorgiev17/checking-whether-my-sortable-uuids-actually-stayed-sorted-in-postgres-43cd"
source: "devto"
category: "news"
tags: ["devto", "devops", "tech-article"]
date: "2026-12-11T03:05:00Z"
metadata:
  tag: "devops"
---

# Checking whether my sortable UUIDs actually stayed sorted in Postgres

> Source: devto | Category: news | 2026-12-11T03:05:00Z

I generated UUIDv7 fast enough that half of consecutive values came out of order, and the resulting Postgres index ended up less dense than one keyed on plain random UUIDs. A 12-bit monotonic counter fixed it to 89.99% leaf density and zero fragmentation.

Reactions: 20
