---
title: "[infoq] Presentation: Not Just I/O: Using Async/Await for Computational Scheduling"
url: "https://www.infoq.com/presentations/async-rust-polars/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
source: "engineering"
category: "engineering"
tags: ["system-design", "architecture", "scalability", "infoq"]
date: "2026-12-11T19:18:53Z"
metadata:
  {}
---

# [infoq] Presentation: Not Just I/O: Using Async/Await for Computational Scheduling

> Source: engineering | Category: engineering | 2026-12-11T19:18:53Z

Presentation: Not Just I/O: Using Async/Await for Computational Scheduling

Orson Peters shares how Polars challenges standard systems dogma by applying async/await to compute-heavy workloads. He discusses isolating CPU and I/O into two distinct executors, implementing custom user-space scheduling primitives, and leveraging morsel-driven parallelism with LIFO task queues to maximize cache locality and achieve predictable, high-throughput data processing.   By Orson Peters
