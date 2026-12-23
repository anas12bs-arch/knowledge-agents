---
title: "Show HN: Recovering your data from an undocumented file format using only vizbin"
url: "https://github.com/scottvr/vizbin"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-23T14:22:27Z"
metadata:
  score: "20"
---

# Show HN: Recovering your data from an undocumented file format using only vizbin

> Source: hackernews | Category: news | 2026-12-23T14:22:27Z

Score: 20 | Comments: 3

The 0.7.0 release is now on PyPi so `pip install vizbin` will get you a working copy of vizbin. The code and documentation is on github where  linked above.<p>The new features are exercised via a walk-through of a real blind recovery of the data inside an obsolete, proprietary, opaque binary file format, showing how each subcommand is used.<p>There have been lots of Binary Visualizaton Tools discussed here on HN in the past, including multiple similarly-named tools called `binviz`; this is <i>vizbin</i>, and to show that it is not just yet another arbitrary binary file visualizer, a new Case Study walk-through is given at <a href="https:&#x2F;&#x2F;github.com&#x2F;scottvr&#x2F;vizbin&#x2F;blob&#x2F;main&#x2F;docs&#x2F;CASE-STUDY.md" rel="nofollow">https:&#x2F;&#x2F;github.com&#x2F;scottvr&#x2F;vizbin&#x2F;blob&#x2F;main&#x2F;docs&#x2F;CASE-STUDY....</a> which, I hope, will not only show the usefulness of vizbin as a tool on its own and not just as an aid in Reverse Engineering, but I&#x27;d love to see some of you post success at actually using it as shown to recover your own old data held hostage by obsolete and undocumented file formats, even when the original application cannot be run to generate blank and progressively modified versions of output files which might help in the deductive reasoning process in traditional RE.<p>It is my belief that vizbin is unique in this ability, and to me it is fun to use. Of course, I&#x27;m also interested in hearing where vizbin wasn&#x27;t enough for you to finish your task both here and as feature requests or bug reports as Issues on the github repo.<p>Thanks for checking it out; I hope you (or your agent harness) find it useful!
