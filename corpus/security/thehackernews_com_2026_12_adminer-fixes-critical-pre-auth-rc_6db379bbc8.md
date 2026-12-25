---
title: "[hacker-news-sec] Adminer Fixes Critical Pre-Auth RCE Flaw, But Official Docker Image Still Ships Vulnerable Version"
url: "https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html"
source: "security"
category: "security"
tags: ["security", "cybersecurity", "infosec", "hacker-news-sec"]
date: "2026-12-25T21:43:08Z"
metadata:
  {}
---

# [hacker-news-sec] Adminer Fixes Critical Pre-Auth RCE Flaw, But Official Docker Image Still Ships Vulnerable Version

> Source: security | Category: security | 2026-12-25T21:43:08Z

Adminer Fixes Critical Pre-Auth RCE Flaw, But Official Docker Image Still Ships Vulnerable Version

Adminer has released version 6.3.4 to close a critical flaw that allowed a visitor without an account to run code on the web server via the login page.

The attack goes through the database management tool's PostgreSQL connection code. Its maintainer rates the flaw 9.8 out of 10 in a security advisory published today and says the official Docker image is affected as it ships.

Updating the usual
