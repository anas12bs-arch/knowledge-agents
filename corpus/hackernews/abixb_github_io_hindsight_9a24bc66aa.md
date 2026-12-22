---
title: "Show HN: I built an HTML tool that decodes HN comment history"
url: "https://abixb.github.io/hindsight/"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-22T01:43:38Z"
metadata:
  score: "29"
---

# Show HN: I built an HTML tool that decodes HN comment history

> Source: hackernews | Category: news | 2026-12-22T01:43:38Z

Score: 29 | Comments: 21

Hello HN,<p>This place has been a blessing and a proving ground for my intellect (on most days) for the past ~9 years now, and I&#x27;ve been lurking here since before even signing up. This was the first HN post that I read after a 11-hour internet binge back in 2014, for reference. [0].<p>Anyway, I finally put together a project that I&#x27;ve been ideating for a long time, and it&#x27;s called &quot;Hindsight: Everything you&#x27;ve said on Hacker News.&quot; This tool pulls all your comments, and then builds a prompt that you can paste into any LLM of your choice; it pulls a small sample of relevant comments using a round robin formula.<p>I decided to build this because HN has been the only &#x27;social media&#x27; that I&#x27;ve consistently had for almost a decade now (I&#x27;ve cycled through so many reddit accounts that I&#x27;ve lost track, and deleted them all for good earlier this year. Never had anything Meta platforms related since 2018.), so it is a fantastic candidate to analyze shifts in my own taste, judgement, interest and beliefs, per my comments.<p>The very first search tool I tried found 61 of my 272 comments and that frustrated me, so I decided to build my own.<p>It uses HN&#x27;s API on Firebase [1]. It samples comments using a round robin formula (explained in &quot;why I built this&quot; page on the site)<p>I hope you like it, and I hope you uncover new, interesting insights about your own shift in tastes, interests and your perspective, over the years, per your comments here on HN.<p>There are also some sample accounts you can analyze, including sama (Sam Altman), pg (Paul Graham) and gdb (Greg D Brockman).<p>Please let me know what you think, and improvements you feel could add value. All processing is done on device.<p>Best,
Abi<p>[0] <a href="https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=8710006">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=8710006</a><p>[1] <a href="https:&#x2F;&#x2F;github.com&#x2F;HackerNews&#x2F;API" rel="nofollow">https:&#x2F;&#x2F;github.com&#x2F;HackerNews&#x2F;API</a><p>Disclosure: Claude (Opus 5.5) helped me build it, and Codex (Astra 6.3) reviewed it, before my own tests.
