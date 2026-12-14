---
title: "My File List Sorts file10 Before file2. `Intl.Collator` Fixes That."
url: "https://dev.to/parsajiravand/my-file-list-sorts-file10-before-file2-intlcollator-fixes-that-17fi"
source: "devto"
category: "news"
tags: ["devto", "webdev", "tech-article"]
date: "2026-12-14T23:35:13Z"
metadata:
  tag: "webdev"
---

# My File List Sorts file10 Before file2. `Intl.Collator` Fixes That.

> Source: devto | Category: news | 2026-12-14T23:35:13Z

Array.prototype.sort() compares everything as a string by default, so a list of filenames or version numbers comes out file1, file10, file2 — and reaching for localeCompare() doesn't save you either, because neither one knows a run of digits is a number. Intl.Collator does.

Reactions: 7
