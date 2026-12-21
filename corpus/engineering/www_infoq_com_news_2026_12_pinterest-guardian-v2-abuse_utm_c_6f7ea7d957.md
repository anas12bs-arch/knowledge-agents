---
title: "[infoq] Pinterest Rebuilds Guardian Abuse Platform, Reducing Indexed Data Scale from 20K to 1K Columns"
url: "https://www.infoq.com/news/2026/12/pinterest-guardian-v2-abuse/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
source: "engineering"
category: "engineering"
tags: ["system-design", "architecture", "scalability", "infoq"]
date: "2026-12-21T19:29:49Z"
metadata:
  {}
---

# [infoq] Pinterest Rebuilds Guardian Abuse Platform, Reducing Indexed Data Scale from 20K to 1K Columns

> Source: engineering | Category: engineering | 2026-12-21T19:29:49Z

Pinterest Rebuilds Guardian Abuse Platform, Reducing Indexed Data Scale from 20K to 1K Columns

Pinterest has rebuilt Guardian, its real-time abuse detection platform, replacing a monolithic architecture with independent execution paths for analytics, continuous event processing, and historical replay. Built on StarRocks, Apache Flink, and Apache Iceberg, Guardian V2 reduces indexed dataset column scale from 20K to 1K and brings feature-discovery queries to sub-second latency.   By Leela Kumili
