---
title: "Show HN: QR Torture Lab – 112 simulated QR code stress tests"
url: "https://threedollarqrcode.com/qr-print-lab/"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-15T17:01:20Z"
metadata:
  score: "3"
---

# Show HN: QR Torture Lab – 112 simulated QR code stress tests

> Source: hackernews | Category: news | 2026-12-15T17:01:20Z

Score: 3 | Comments: 2

I built a tool for &quot;stress-testing&quot; QR codes. You upload a QR code and it runs 112 simulated tests across 7 stress conditions (blur, glare, darkness, perspective distortion, folds, scratches, and obstruction.)<p>As an engineer, what I found particularly interesting was how the two decoders jsQR and ZXing vary when given the same image. In one test jsQR passed 44 of 112 simulations while ZXing passed 33. They disagreed on 11 identical images (9.8%).<p>The tool is free, No account needed and everything runs in your browser.<p>I&#x27;d be interested in hearing how others would improve the simulation methodology.
