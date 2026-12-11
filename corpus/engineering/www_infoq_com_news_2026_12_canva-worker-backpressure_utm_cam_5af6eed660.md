---
title: "[infoq] Canva Adds Adaptive Backpressure to Queue Workers to Limit Dependency Overload"
url: "https://www.infoq.com/news/2026/12/canva-worker-backpressure/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
source: "engineering"
category: "engineering"
tags: ["system-design", "architecture", "scalability", "infoq"]
date: "2026-12-11T19:18:53Z"
metadata:
  {}
---

# [infoq] Canva Adds Adaptive Backpressure to Queue Workers to Limit Dependency Overload

> Source: engineering | Category: engineering | 2026-12-11T19:18:53Z

Canva Adds Adaptive Backpressure to Queue Workers to Limit Dependency Overload

Canva introduced Worker Backpressure, which adjusts queue worker concurrency based on processing failures. Integrated into its shared queue library, it reduces pressure on unhealthy dependencies without an external coordinator. During a 32.5-hour sustained overload, workers completed 63.3 million messages while 1.8 million processing attempts failed, with just 22 reaching the Dead Letter Queue.   By Leela Kumili
