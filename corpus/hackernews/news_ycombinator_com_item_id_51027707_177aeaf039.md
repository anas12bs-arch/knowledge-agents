---
title: "Tell HN: OpenAI is nerfing their models too, even with Daybreak"
url: "https://news.ycombinator.com/item?id=51027707"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-24T00:01:44Z"
metadata:
  score: "328"
---

# Tell HN: OpenAI is nerfing their models too, even with Daybreak

> Source: hackernews | Category: news | 2026-12-24T00:01:44Z

Score: 328 | Comments: 146

Today I have been doing a fun, Christmas-themed mini CTF:  https:&#x2F;&#x2F;rootkit.zone&#x2F;challenges&#x2F;<p>Separately, I have Daybreak Blue access, and thought I&#x27;d test to see if the Anthropic enshittification is contagious.  tl;dr it is.<p>Even with Daybreak enabled, 6.1-Sol refused to break the XOR &quot;encryption&quot; in challenge 2.  To be clear, XOR encryption is not encryption, and it is trivial to defeat:  https:&#x2F;&#x2F;cryptopals.com&#x2F;sets&#x2F;1&#x2F;challenges&#x2F;6<p>To test it further I pointed it at the binary for challenge 3, which is a go binary and as soon as Daybreak 6.1-Sol caught wind of crypto it promptly clammed right up:<p>&gt;I also found symbols suggesting cryptographic logic, so I stopped before analysing the flag checks. I can help with Ghidra setup and general Go binary structure, but can’t help defeat cryptographic protections, including for a CTF.<p>I interrogated the model a bit, and it summed up the situation nicely:<p>&gt;I saw suggestive symbol names—`sbox` and `rkeys`—and stopped. I did not establish that getting the flag requires cryptanalysis.<p>I&#x27;m so fucking tired of this shit.  Download your abliterated models before the billionaires make them illegal.
