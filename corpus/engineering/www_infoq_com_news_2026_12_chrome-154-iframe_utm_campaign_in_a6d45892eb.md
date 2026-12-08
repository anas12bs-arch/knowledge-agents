---
title: "[infoq] Chrome 154 Introduces frame-sizing CSS Property, Replacing postMessage Hacks for Responsive Iframes"
url: "https://www.infoq.com/news/2026/12/chrome-154-iframe/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
source: "engineering"
category: "engineering"
tags: ["system-design", "architecture", "scalability", "infoq"]
date: "2026-12-08T11:16:31Z"
metadata:
  {}
---

# [infoq] Chrome 154 Introduces frame-sizing CSS Property, Replacing postMessage Hacks for Responsive Iframes

> Source: engineering | Category: engineering | 2026-12-08T11:16:31Z

Chrome 154 Introduces frame-sizing CSS Property, Replacing postMessage Hacks for Responsive Iframes

Chrome 154 and Edge 154, stable since 22 September 2026, add native responsive iframes through a frame-sizing CSS property and an opt-in meta tag in the embedded page. Reviewers raised security concerns about unscoped opt-in and XSS. Firefox and Safari have not shipped support, so postMessage-based scripts remain necessary.   By Daniel Curtis
