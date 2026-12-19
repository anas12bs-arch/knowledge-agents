---
title: "I Logged the Row Count and Paid for the Query Twice"
url: "https://dev.to/ssukhpinder/i-logged-the-row-count-and-paid-for-the-query-twice-31k6"
source: "devto"
category: "news"
tags: ["devto", "programming", "tech-article"]
date: "2026-12-19T12:04:43Z"
metadata:
  tag: "programming"
---

# I Logged the Row Count and Paid for the Query Twice

> Source: devto | Category: news | 2026-12-19T12:04:43Z

I added a Count() to a summary endpoint for one log line, and my allocations jumped. The query was deferred LINQ, so counting it ran the whole projection a second time. Measured, with the fix.

Reactions: 1
