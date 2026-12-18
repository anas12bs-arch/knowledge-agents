---
title: "[infoq] LinkedIn Uses Database PIN to Preserve Consistency During Live Database Migrations"
url: "https://www.infoq.com/news/2026/12/linkedin-database-pin-migration/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
source: "engineering"
category: "engineering"
tags: ["system-design", "architecture", "scalability", "infoq"]
date: "2026-12-18T18:26:18Z"
metadata:
  {}
---

# [infoq] LinkedIn Uses Database PIN to Preserve Consistency During Live Database Migrations

> Source: engineering | Category: engineering | 2026-12-18T18:26:18Z

LinkedIn Uses Database PIN to Preserve Consistency During Live Database Migrations

LinkedIn introduced Database Pin, a per-entity routing mechanism for migrating financial systems from Oracle to MySQL without downtime. The approach uses short-lived records, bidirectional replication, and feature flags to preserve read-after-write consistency while gradually moving live traffic.   By Leela Kumili
