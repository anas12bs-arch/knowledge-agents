---
title: "I checked what Postgres's new compression default actually changes"
url: "https://dev.to/alexgeorgiev17/i-checked-what-postgress-new-compression-default-actually-changes-16d2"
source: "devto"
category: "news"
tags: ["devto", "devops", "tech-article"]
date: "2026-12-27T14:56:48Z"
metadata:
  tag: "devops"
---

# I checked what Postgres's new compression default actually changes

> Source: devto | Category: news | 2026-12-27T14:56:48Z

Postgres 19 quietly swapped its default TOAST compression from pglz to lz4. Inserting the same repetitive text was 13 times faster under the new default, but copying rows between tables silently kept the old method regardless of what I'd set.

Reactions: 7
