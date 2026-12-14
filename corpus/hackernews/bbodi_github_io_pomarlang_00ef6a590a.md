---
title: "Show HN: Pomar – Small, fast compiling, system programming language"
url: "https://bbodi.github.io/pomarlang/"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-14T23:35:10Z"
metadata:
  score: "52"
---

# Show HN: Pomar – Small, fast compiling, system programming language

> Source: hackernews | Category: news | 2026-12-14T23:35:10Z

Score: 52 | Comments: 61

Pomar is a small system language that builds 50k lines in ~48 ms and 48 MB of RAM, with every mutation, allocation, and resource hand-over visible right at the call site.<p>These three priorities lead the design:
- instant build times
- easy to read, context-free greppable syntax, with call site mandatory mutability markers and linear types
- AI-friendly (fast build times, low memory usage, whole language guide is &lt;1k lines, useful error messages and suggestions etc)
- batteries included: std, vendor modules, `build`, `test`, `fmt`, `api`, `check --watch` and native LSP.
