---
title: "Show HN: A benchmark for Libc string/memory functions"
url: "https://github.com/ClickHouse/libcBench"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-23T14:22:27Z"
metadata:
  score: "36"
---

# Show HN: A benchmark for Libc string/memory functions

> Source: hackernews | Category: news | 2026-12-23T14:22:27Z

Score: 36 | Comments: 1

When switching between different libc implementations, like glibc, musl, llvm-libc, and cosmopolitan-libc, the main problem is the performance of functions like memcpy, memchr, and similar.<p>It is extremely hard to test these functions because benchmarks often do not represent real applications, where performance depends on - the distribution of sizes of arguments; - their relative locations in space and time; - how the memory is accessed before and after usage; - the multi-threaded usage; - the CPU architecture and the particular instruction set and model; - conformance on corner cases.<p>To my knowledge, this is the first benchmark to accommodate this amount of detail.
