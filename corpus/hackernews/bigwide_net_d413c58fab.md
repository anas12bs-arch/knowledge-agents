---
title: "Show HN: Big Wide – A social network built on RSS"
url: "https://bigwide.net/"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2027-01-02T02:43:37Z"
metadata:
  score: "124"
---

# Show HN: Big Wide – A social network built on RSS

> Source: hackernews | Category: news | 2027-01-02T02:43:37Z

Score: 124 | Comments: 39

I&#x27;m Tim, creator of the Big Wide network project (bigwide.net).<p>This summer I came across rss.chat, a project by Dave Winer that showed how to make comments available via RSS. No RSS reader supported it at the time, but I liked the idea. One thing was missing, though: to write a comment, you still had to visit the website and log in. I wanted to be able to reply directly from my RSS reader, without having to create an account on every site I wanted to comment on. After a few weeks of pondering, I found what I was looking for in Webmention, a W3C standard originally developed by the IndieWeb community. I also found SocialSpec, which shows how to give a website a social media profile using only static HTML files, and inspired me to use domains as handles. It occurred to me that, between these three projects, we already had most of the building blocks of a decentralized social network. A comment is a feed item. A comment thread is a feed. A discussion group is a feed. A like is a comment containing a single emoji. Your identity is a domain name. That became Big Wide.<p>A crazy project to combine existing standards, with as little glue as possible (there is still a lot!!), to create a decentralized social network of interchangeable parts. That allows writing clients that can compete, in functionality and UX, with commercial social networks. And that is desirable for publishers, as it gives them control over their own identity, content, and community.<p>Functionally, the specs cover almost the whole spectrum of social media, all based on RSS (and JSON Feed) and HTML (plus Markdown): classic long-form articles (just with comments and reactions), podcasts, Twitter-like short-form posts, Reddit-like discussion groups, Instagram-like card-based multi-image feeds, TikTok-like fullscreen streaming video feeds, private and member-only feeds…<p>There is <i>a ton</i> of software to try already (mind you, this is not production-ready, but worth trying!): a fully featured client (Downread.com), simple, personal servers (called PUPS), a server for discussion groups and retrofitting existing feeds with social media features (rssmention), a system to manage profiles and receive mentions on existing sites (Masthead) and a WordPress plugin that extends WP’s built-in comments with Big Wide features and allows creating social profiles. I have set up forums to try and a few demo feeds.<p><a href="https:&#x2F;&#x2F;bigwide.net&#x2F;try&#x2F;" rel="nofollow">https:&#x2F;&#x2F;bigwide.net&#x2F;try&#x2F;</a> shows you how to get started - no account needed for browsing. Or watch the video if you prefer that (<a href="https:&#x2F;&#x2F;www.youtube.com&#x2F;watch?v=sgUAz6UdCb4" rel="nofollow">https:&#x2F;&#x2F;www.youtube.com&#x2F;watch?v=sgUAz6UdCb4</a>).<p>Questions and feedback welcome. Please help get the web back.
