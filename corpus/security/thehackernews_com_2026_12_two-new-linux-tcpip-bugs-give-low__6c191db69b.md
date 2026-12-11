---
title: "[hacker-news-sec] Two New Linux TCP/IP Bugs Give a Low-Privilege Account Root Without a User Namespace"
url: "https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html"
source: "security"
category: "security"
tags: ["security", "cybersecurity", "infosec", "hacker-news-sec"]
date: "2026-12-11T03:04:50Z"
metadata:
  {}
---

# [hacker-news-sec] Two New Linux TCP/IP Bugs Give a Low-Privilege Account Root Without a User Namespace

> Source: security | Category: security | 2026-12-11T03:04:50Z

Two New Linux TCP/IP Bugs Give a Low-Privilege Account Root Without a User Namespace

Two flaws in the Linux kernel's TCP/IP code can let an ordinary local user gain root on an unpatched machine, security researcher Hyunwoo Kim reported yesterday.

His exploits did not need a user namespace, a kernel feature that defenders often restrict to make this kind of attack harder. Fixes for both are already in the main Linux branches.

The flaws sit in how the kernel handles network
