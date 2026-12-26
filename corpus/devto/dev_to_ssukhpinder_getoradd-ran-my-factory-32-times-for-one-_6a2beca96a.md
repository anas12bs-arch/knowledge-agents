---
title: "GetOrAdd Ran My Factory 32 Times for One Key"
url: "https://dev.to/ssukhpinder/getoradd-ran-my-factory-32-times-for-one-key-3df4"
source: "devto"
category: "news"
tags: ["devto", "programming", "tech-article"]
date: "2026-12-26T07:52:51Z"
metadata:
  tag: "programming"
---

# GetOrAdd Ran My Factory 32 Times for One Key

> Source: devto | Category: news | 2026-12-26T07:52:51Z

ConcurrentDictionary.GetOrAdd doesn't lock your value factory. Under concurrent misses on a cold key it runs on every thread, and if the factory has side effects you pay for all of them. Here's the measurement and the Lazy fix.

Reactions: 0
