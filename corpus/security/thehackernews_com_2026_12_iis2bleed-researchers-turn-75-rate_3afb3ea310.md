---
title: "[hacker-news-sec] IIS2Bleed: Researchers Turn 7.5-Rated Windows Flaw Into Unauthenticated RCE on IIS Servers"
url: "https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html"
source: "security"
category: "security"
tags: ["security", "cybersecurity", "infosec", "hacker-news-sec"]
date: "2026-12-09T21:50:56Z"
metadata:
  {}
---

# [hacker-news-sec] IIS2Bleed: Researchers Turn 7.5-Rated Windows Flaw Into Unauthenticated RCE on IIS Servers

> Source: security | Category: security | 2026-12-09T21:50:56Z

IIS2Bleed: Researchers Turn 7.5-Rated Windows Flaw Into Unauthenticated RCE on IIS Servers

A flaw in HTTP.sys, the Windows driver that answers web requests for IIS, can leak a server's memory to anyone who can reach it over the network.

Researchers at the security companies HWG Sababa and Equixly demonstrated in a lab that the leak can expose an ASP.NET application's cryptographic keys, allowing an attacker to run commands without logging in.

Microsoft fixed the flaw, tracked as
