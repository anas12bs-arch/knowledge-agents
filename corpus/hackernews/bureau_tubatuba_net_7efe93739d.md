---
title: "Show HN: Bureau – Write your C++ game UI with React"
url: "https://bureau.tubatuba.net/"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-28T10:07:30Z"
metadata:
  score: "5"
---

# Show HN: Bureau – Write your C++ game UI with React

> Source: hackernews | Category: news | 2026-12-28T10:07:30Z

Score: 5 | Comments: 0

I originally wrote Microlandia[1] as a web game in TypeScript. Some time ago ago, I embarked on the very fun project of bringing it to tvOS, and it became clear to me that in order to be truly cross-platform, the game had to be rewritten in C++.<p>That’s when I started having nightmares about porting my beautiful React components to C++ (kind of a true story, I did have at least one nightmare about coding the game).<p>So I decided to study how React Native works try and see if Flexbox primitives in Vulkan&#x2F;D3D&#x2F;Metal can be used create components, and voilà! Bureau was born,
true React, with hot-reload and typescript, without the DOM and straight to the graphics API.<p>I was able to use all the components of Microlandia that I had written in React, with simple changes, and it&#x27;s what i&#x27;ve been shipping for a few months for Windows, Mac, Linux, Android, iOS and -my favorite- tvOS<p>I think this is just too much of a cool thing for it to be just for one game, if I do say so myself. So I open-sourced, MIT-Licensed.<p>1. <a href="https:&#x2F;&#x2F;microlandia.city" rel="nofollow">https:&#x2F;&#x2F;microlandia.city</a>
