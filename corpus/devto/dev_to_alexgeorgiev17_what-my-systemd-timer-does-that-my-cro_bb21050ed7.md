---
title: "What my systemd timer does that my cron job didn't"
url: "https://dev.to/alexgeorgiev17/what-my-systemd-timer-does-that-my-cron-job-didnt-52k6"
source: "devto"
category: "news"
tags: ["devto", "devops", "tech-article"]
date: "2026-12-31T12:20:37Z"
metadata:
  tag: "devops"
---

# What my systemd timer does that my cron job didn't

> Source: devto | Category: news | 2026-12-31T12:20:37Z

I replaced a one-line cron job with a systemd timer and measured what actually changed: a 90-second job overlapped itself every 60 seconds under cron but never did under systemd, and four missed ticks vanished under cron while systemd caught up exactly once.

Reactions: 1
