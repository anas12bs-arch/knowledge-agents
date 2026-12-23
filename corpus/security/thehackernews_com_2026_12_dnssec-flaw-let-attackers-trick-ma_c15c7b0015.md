---
title: "[hacker-news-sec] DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged Answers"
url: "https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html"
source: "security"
category: "security"
tags: ["security", "cybersecurity", "infosec", "hacker-news-sec"]
date: "2026-12-23T14:22:24Z"
metadata:
  {}
---

# [hacker-news-sec] DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged Answers

> Source: security | Category: security | 2026-12-23T14:22:24Z

DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged Answers

A flaw in DNSSEC validation allowed three widely used DNS resolvers, BIND, Knot Resolver, and PowerDNS Recursor, to return forged addresses for nonexistent names and mark the answers as authenticated.

An attacker needed only a DNSSEC-signed domain of their own to make a vulnerable resolver serve forged answers for nonexistent names in the parent zone above it, without intercepted traffic or
