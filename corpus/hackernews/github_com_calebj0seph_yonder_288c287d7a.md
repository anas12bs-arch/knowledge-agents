---
title: "Show HN: Yonder – Fast, real-time code sync over SSH for remote dev boxes"
url: "https://github.com/calebj0seph/yonder"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2027-01-02T02:43:38Z"
metadata:
  score: "20"
---

# Show HN: Yonder – Fast, real-time code sync over SSH for remote dev boxes

> Source: hackernews | Category: news | 2027-01-02T02:43:38Z

Score: 20 | Comments: 3

I built this as I often work on computer graphics-adjacent projects where my agents frequently need to render things on the GPU and capture them, or run tests that involve the GPU. I have my agents offload these tasks to my dev boxes, where they need to sync the changed code on every command. None of the existing tooling for this quite worked for me (rsync not having built-in file watching or good Windows support, Mutagen not being maintained anymore) so I built Yonder. Hope someone else finds it useful!
