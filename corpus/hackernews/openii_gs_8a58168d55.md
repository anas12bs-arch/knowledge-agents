---
title: "Show HN: 99% compatible MIT-licensed cleanroom implementation of Apple IIe ROM"
url: "https://openii.gs/"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-17T22:20:39Z"
metadata:
  score: "29"
---

# Show HN: 99% compatible MIT-licensed cleanroom implementation of Apple IIe ROM

> Source: hackernews | Category: news | 2026-12-17T22:20:39Z

Score: 29 | Comments: 7

This is something that only 3 or 4 companies did before, because the 8-bit Apple II ROM is expected to handle entry at over 250 addresses, many of which aren&#x27;t documented or even intended to be used as ROM entry points. The general estimation is that you&#x27;d need about a million 1984 dollars, a dozen humans, and two years to get a highly compatible clone. Licensing BASIC from Microsoft (as VTech&#x2F;Laser did) gave you a leg up on the effort. Fortunately Microsoft 6502 BASIC is MIT-licensed as of 2025, so this effort certainly benefits from it.<p>Anyway, this was about one week of work, with two properly siloed Claude instances (Implementor and Lab), using a couple resets. The (intentionally Clauddish) website allows you to trace the provenance of ROM bytes, and even explains how &quot;convergence&quot; (the same byte at the same position in both ROMs) emerges when you pin routines at addresses and specify timings as part of your lab measurements. The result is currently 99.7% compatible (measured by booting nearly 2000 disks in 10 minutes and comparing screenshots at a few intervals), exceeding other Apple II family members and clones by a few percentage points.<p>The Lab accepts JSON &quot;tickets&quot; (requests for lab measurements) from the Implementor (which is on a different machine and is not permitted to see a single byte of the &quot;reference&quot; ROM, only a curated list of public documentation) and replies with the measured behavior, including any timing information requested. The Implementor then writes any necessary code or fixes and runs through its build process which includes &quot;packing&quot; all the routines and entry points into the ROM space.<p>Because of this, you&#x27;re free to publicly share your neat Apple IIe tweaked ROM (take our &#x27;netboot&#x27; branch, for example), sell your clone on Aliexpress (kidding, but I&#x27;d buy one), or just enjoy the knowledge that emulating the IIe does not require piracy to get the ROM image. One of our goals is also to be a complete-enough specification for any LLM to generate a whole new compatible ROM in a reasonable amount of time, ideally a day or less.<p>Github issues and PRs are always welcome.
