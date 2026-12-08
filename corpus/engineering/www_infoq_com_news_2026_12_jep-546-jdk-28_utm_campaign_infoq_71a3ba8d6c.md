---
title: "[infoq] JEP 546 Lets ZGC Size Its Own Heap in JDK 28, Behind an Opt-In Flag"
url: "https://www.infoq.com/news/2026/12/jep-546-jdk-28/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
source: "engineering"
category: "engineering"
tags: ["system-design", "architecture", "scalability", "infoq"]
date: "2026-12-08T11:16:31Z"
metadata:
  {}
---

# [infoq] JEP 546 Lets ZGC Size Its Own Heap in JDK 28, Behind an Opt-In Flag

> Source: engineering | Category: engineering | 2026-12-08T11:16:31Z

JEP 546 Lets ZGC Size Its Own Heap in JDK 28, Behind an Opt-In Flag

JEP 546 adds opt-in adaptive heap sizing to ZGC in JDK 28. With -XX:+ZAdaptiveHeapSizing, the collector sizes the heap itself within nearly all of physical memory, tunable via -XX:ZGCIntensity. It supplies the 2 MB initial heap behind JEP 545's startup gains.   By A N M Bazlur Rahman
