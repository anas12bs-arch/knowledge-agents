---
title: "Show HN: VG – A heterogeneous parallel language for CPUs and GPUs"
url: "https://github.com/Kaiyao-Ge/vg-api"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-30T03:52:06Z"
metadata:
  score: "7"
---

# Show HN: VG – A heterogeneous parallel language for CPUs and GPUs

> Source: hackernews | Category: news | 2026-12-30T03:52:06Z

Score: 7 | Comments: 0

Hi HN, I&#x27;m developing a new programming language called VG, which I hope it allows user to comfortably writing both CPU and GPU codes.<p>At very begining I was just tormented by CG homework, because I really don&#x27;t like the way GL pass data between CPU and GPU. I want a language which can pass data by argument, and easily enough to use, at least easier than vulkan. I really think exiting GPU programming model always ask users to determine something they don&#x27;t need. VG is tring to make programmer just focus on algorithms, other questions like where needs sync and which datas should keep in VRAM, are more naturally to be answered by the complier.<p>So VG attempt to clearly define parallel semantics to make complier knows what is the best way to organize data storage and execution process. Changing how a matrix is   accessed, the compiler can re-evaluate its physical layout; breaking a single function into multiple functions, the compiler can re-combine the underlying computations; using computation results for rendering, the compiler can manage resource binding and sync; repeatedly calling the same function each loop, the compiler can determine which results can be reused. Writing CPU&#x2F;GPU codes in one language is more like a &quot;Free gift&quot; now.<p>Of course VG is still a long way from fully achieving this goal, sometimes it just perform closly to CUDA or Taichi, sometimes it&#x27;s even slower. But I am still tring to balance the good habbit of coding an high performance computing, HPC shouldn&#x27;t be such hard in codes.
