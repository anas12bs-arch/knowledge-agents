---
title: "The Exception Was Caught. The Heap Was Not: A Use-After-Free in V8's JSON Parser (CVE-2026-143945)"
url: "https://dev.to/dohyeontech/the-exception-was-caught-the-heap-was-not-a-use-after-free-in-v8s-json-parser-cve-2026-143945-1bin"
source: "devto"
category: "news"
tags: ["devto", "javascript", "tech-article"]
date: "2026-12-18T13:44:11Z"
metadata:
  tag: "javascript"
---

# The Exception Was Caught. The Heap Was Not: A Use-After-Free in V8's JSON Parser (CVE-2026-143945)

> Source: devto | Category: news | 2026-12-18T13:44:11Z

On 17 December the Node.js project published a critical advisory for a memory corruption bug in JSON.parse(). The parser rejects a deeply nested malformed document, throws SyntaxError exactly as designed, and leaves its per-level HandleScopes closed out of order behind it. try/catch does not help, because the damage is already done. Every 26.x release is affected, 22 and 24 are not, and the fix is a September V8 commit that took until 26.15.1 to reach the LTS line.

Reactions: 2
