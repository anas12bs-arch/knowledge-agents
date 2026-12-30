---
title: "[infoq] Article: When Swift Actors Are Not Enough: Preventing Stale Results and Cancellation Races"
url: "https://www.infoq.com/articles/swift-concurrency-stale-results-cancellation-races/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
source: "engineering"
category: "engineering"
tags: ["system-design", "architecture", "scalability", "infoq"]
date: "2026-12-30T11:23:05Z"
metadata:
  {}
---

# [infoq] Article: When Swift Actors Are Not Enough: Preventing Stale Results and Cancellation Races

> Source: engineering | Category: engineering | 2026-12-30T11:23:05Z

Article: When Swift Actors Are Not Enough: Preventing Stale Results and Cancellation Races

In this article, we will examine how to manage asynchronous state update involving shared network requests and late responses. We will explore why actor isolation and Sendable alone cannot guarantee correct UI state and how ownership and cancellation govern an operation’s lifetime, while commit authority determines whether its result is still valid for the current request and session.   By Abhishek Gang Deb
