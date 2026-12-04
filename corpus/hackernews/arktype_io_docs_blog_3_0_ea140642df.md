---
title: "Show HN: ArkType 3.0 – Set-theoretic precompiled TS validator"
url: "https://arktype.io/docs/blog/3.0"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-04T08:58:22Z"
metadata:
  score: "41"
---

# Show HN: ArkType 3.0 – Set-theoretic precompiled TS validator

> Source: hackernews | Category: news | 2026-12-04T08:58:22Z

Score: 41 | Comments: 13

ibrary author here!<p>since our last major release, agentic dev has drastically shifted the trade offs between a purely dynamic library import and an extra build step that can optimize bundle size and startup time.<p>arktype 3.0&#x27;s headline feature is `@ark&#x2F;aot`, which allows users to opt into a precompilation process that fully leverages the capabilities of our set-theoretic type system to output JS that is 15x faster to validate, 21x smaller and 63x quicker to start than Zod 4.<p>in our internal tests, agents have generally been successful in one shotting a migration, so testing it out on a branch is cheap!<p>would love to hear your thoughts and answer any questions.<p>thanks,
David
