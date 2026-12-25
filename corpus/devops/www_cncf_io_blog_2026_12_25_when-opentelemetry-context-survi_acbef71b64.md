---
title: "[cncf] When OpenTelemetry context survives a message broker, and when it doesn’t"
url: "https://www.cncf.io/blog/2026/12/25/when-opentelemetry-context-survives-a-message-broker-and-when-it-doesnt/"
source: "devops"
category: "infrastructure"
tags: ["devops", "infrastructure", "cloud", "kubernetes", "cncf"]
date: "2026-12-25T16:51:34Z"
metadata:
  {}
---

# [cncf] When OpenTelemetry context survives a message broker, and when it doesn’t

> Source: devops | Category: infrastructure | 2026-12-25T16:51:34Z

When OpenTelemetry context survives a message broker, and when it doesn’t

A request comes in over HTTP, a service publishes a message to Kafka, and another service picks it up. Both services create spans and nothing logs an error. But the consumer&#8217;s spans are in a different...
