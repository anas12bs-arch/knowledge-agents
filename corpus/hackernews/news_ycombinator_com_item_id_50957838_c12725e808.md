---
title: "Show HN: Assert – A new way to review software"
url: "https://news.ycombinator.com/item?id=50957838"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-19T22:48:37Z"
metadata:
  score: "26"
---

# Show HN: Assert – A new way to review software

> Source: hackernews | Category: news | 2026-12-19T22:48:37Z

Score: 26 | Comments: 19

Hi HN!<p>I’m Devin, one of the co-founders here at Assert. We think a few things should change about how we build software as coding agents become more capable. So we built a dedicated environment for delegating and reviewing engineering work around these ideas:<p>1. Review the product before the code. Source code is often complex; good products are usually simple. When an agent hands you work, you should be able to interact with a preview of what it built before digging into the implementation.<p>2. Delegate, don’t micromanage. You wouldn’t watch your coworkers as they write code. Why do that with agents? Kick off work asynchronously and treat PRs, rather than agent sessions, as the source of truth.<p>3. Make code review more rigorous, not less. As writing code gets cheaper, understanding and verifying it becomes more important and we should raise the bar for what code is merged.<p>You can read more here: <a href="https:&#x2F;&#x2F;assert.dev&#x2F;writing&#x2F;new-way-of-reviewing-software" rel="nofollow">https:&#x2F;&#x2F;assert.dev&#x2F;writing&#x2F;new-way-of-reviewing-software</a>; try it out here: <a href="https:&#x2F;&#x2F;assert.dev&#x2F;download" rel="nofollow">https:&#x2F;&#x2F;assert.dev&#x2F;download</a>.<p>Here are a few UI previews from our own repo (would take a look on desktop, not mobile). These are branch preview of changes to Assert, in Assert:
Move selected conversations to their new status when resolved together: <a href="https:&#x2F;&#x2F;app.assert.dev&#x2F;s&#x2F;rNri14Drsak" rel="nofollow">https:&#x2F;&#x2F;app.assert.dev&#x2F;s&#x2F;rNri14Drsak</a> (before&#x2F;after video) and <a href="https:&#x2F;&#x2F;app.assert.dev&#x2F;s&#x2F;GRZlnVdgDVI" rel="nofollow">https:&#x2F;&#x2F;app.assert.dev&#x2F;s&#x2F;GRZlnVdgDVI</a> (interactive page preview)
Keeping video speed menu scrollable: <a href="https:&#x2F;&#x2F;app.assert.dev&#x2F;s&#x2F;9sZeYiNDs-4" rel="nofollow">https:&#x2F;&#x2F;app.assert.dev&#x2F;s&#x2F;9sZeYiNDs-4</a> (interactive component)
Fix with agent before the session loads: <a href="https:&#x2F;&#x2F;app.assert.dev&#x2F;s&#x2F;6XCfqh2wIt4" rel="nofollow">https:&#x2F;&#x2F;app.assert.dev&#x2F;s&#x2F;6XCfqh2wIt4</a> (before&#x2F;after video)<p>And here are a couple of example OSS PRs you can explore:
t3code&#x2F;#47985: <a href="https:&#x2F;&#x2F;app.assert.dev&#x2F;review&#x2F;github&#x2F;pingdotgg&#x2F;t3code&#x2F;47985" rel="nofollow">https:&#x2F;&#x2F;app.assert.dev&#x2F;review&#x2F;github&#x2F;pingdotgg&#x2F;t3code&#x2F;47985</a>
excalidraw&#x2F;#11935: <a href="https:&#x2F;&#x2F;app.assert.dev&#x2F;review&#x2F;github&#x2F;excalidraw&#x2F;excalidraw&#x2F;11935" rel="nofollow">https:&#x2F;&#x2F;app.assert.dev&#x2F;review&#x2F;github&#x2F;excalidraw&#x2F;excalidraw&#x2F;1...</a><p>Assert is available on web and desktop. You can sign in with your GitHub account with a few clicks and everything you review will be synced bidirectionally. We’re opening up access and a free trial to the first 100 users so that we can get manageable feedback.<p>We’ve had a lot of fun building this and are excited to continue - we’d love to hear about your experience using it. Drop a comment with any features you’d want to see in the product!
