---
title: "Warn HN: Vultr server down for 3 days, support unreachable"
url: "https://news.ycombinator.com/item?id=51031812"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-24T04:46:28Z"
metadata:
  score: "60"
---

# Warn HN: Vultr server down for 3 days, support unreachable

> Source: hackernews | Category: news | 2026-12-24T04:46:28Z

Score: 60 | Comments: 20

Just an FYI in case anyone is relying on Vultr: One of our production servers has been down for 3 days and counting.<p>We&#x27;ve opened numerous support tickets and received zero response or explanation. The instance is still being billed.<p>The error is entirely on the Vultr side, we haven&#x27;t changed anything. The instance is accessible via web console but not receiving a DHCP lease, and thus can&#x27;t be accessed.<p>I suspect it&#x27;s related to Singapore region maintenance they did a few days ago.<p>Going offline is annoying but not unexpected; 3 days with zero contact and no response to our tickets is extremely bad.<p>This is the first major issue I&#x27;ve had with Vultr; we run about 5 production servers with them. We&#x27;re now in the process of switching away.
