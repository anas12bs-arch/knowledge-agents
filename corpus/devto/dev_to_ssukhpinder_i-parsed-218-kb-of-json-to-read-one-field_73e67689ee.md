---
title: "I Parsed 218 KB of JSON to Read One Field"
url: "https://dev.to/ssukhpinder/i-parsed-218-kb-of-json-to-read-one-field-5b1e"
source: "devto"
category: "news"
tags: ["devto", "programming", "tech-article"]
date: "2026-12-28T10:07:36Z"
metadata:
  tag: "programming"
---

# I Parsed 218 KB of JSON to Read One Field

> Source: devto | Category: news | 2026-12-28T10:07:36Z

A webhook router only needs one top-level field, but JsonDocument indexes the whole body to hand it over. I benchmarked that against a Utf8JsonReader that bails early, and the real cost turned out to be CPU, not allocations.

Reactions: 0
