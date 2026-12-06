---
title: "I swapped nginx for Caddy and lost my access log without noticing"
url: "https://dev.to/alexgeorgiev17/i-swapped-nginx-for-caddy-and-lost-my-access-log-without-noticing-2d94"
source: "devto"
category: "news"
tags: ["devto", "devops", "tech-article"]
date: "2026-12-06T12:28:06Z"
metadata:
  tag: "devops"
---

# I swapped nginx for Caddy and lost my access log without noticing

> Source: devto | Category: news | 2026-12-06T12:28:06Z

I rewrote a working nginx reverse proxy as a Caddyfile: it got about 39% shorter, served a gzip static file at about the same speed, but silently dropped request logging and had no way to reproduce nginx's rate limiting out of the box.

Reactions: 5
