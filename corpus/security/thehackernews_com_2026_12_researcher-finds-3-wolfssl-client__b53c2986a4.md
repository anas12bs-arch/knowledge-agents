---
title: "[hacker-news-sec] Researcher Finds 3 wolfSSL Client Certificate Bypasses, All Patched With No CVEs to Track"
url: "https://thehackernews.com/2026/12/researcher-finds-3-wolfssl-client.html"
source: "security"
category: "security"
tags: ["security", "cybersecurity", "infosec", "hacker-news-sec"]
date: "2026-12-25T16:51:33Z"
metadata:
  {}
---

# [hacker-news-sec] Researcher Finds 3 wolfSSL Client Certificate Bypasses, All Patched With No CVEs to Track

> Source: security | Category: security | 2026-12-25T16:51:33Z

Researcher Finds 3 wolfSSL Client Certificate Bypasses, All Patched With No CVEs to Track

An nginx server that rejected a client's certificate accepted the same client's next request, because the failed first attempt had changed which certificate authorities the server trusted.

The result, disclosed this week by security researcher Abhinav Agarwal, is one of three ways he found to get past client certificate authentication in wolfSSL, a TLS library that servers and embedded devices
