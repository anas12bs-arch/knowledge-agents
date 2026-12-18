---
title: "[infoq] Article: How Large JSON Payloads and Async Fan-Out Created GC Spikes During Performance Testing"
url: "https://www.infoq.com/articles/large-json-payloads-async-fan-out-gc-spikes/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
source: "engineering"
category: "engineering"
tags: ["system-design", "architecture", "scalability", "infoq"]
date: "2026-12-18T13:44:02Z"
metadata:
  {}
---

# [infoq] Article: How Large JSON Payloads and Async Fan-Out Created GC Spikes During Performance Testing

> Source: engineering | Category: engineering | 2026-12-18T13:44:02Z

Article: How Large JSON Payloads and Async Fan-Out Created GC Spikes During Performance Testing

During a migration from WebSphere on Java 8 to Tomcat on OpenShift, sustained load testing revealed garbage collection pauses of about 500 ms and erratic p99 response times. The authors trace the problem to CompletableFuture fan-out without a dedicated executor, MDC context left on pooled threads, and a non-thread-safe HashSet, then walk through the three targeted fixes.   By Raju Challagundla, Dharma Gorja
