---
title: "Show HN: A logic puzzle game where you guide lasers with mirrors and portals"
url: "https://lasergrid.app/?from=rd-hn2"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-14T05:49:32Z"
metadata:
  score: "16"
---

# Show HN: A logic puzzle game where you guide lasers with mirrors and portals

> Source: hackernews | Category: news | 2026-12-14T05:49:32Z

Score: 16 | Comments: 11

The concept of the game is figuring out how to guide lasers to their objectives using mirrors and later other mechanics like beam splitters, portals, linked grids and more.<p>The game has an added element of finding the solution that gets every star, which requires using all pieces on the board, and there’s only one such solution per level.<p>If the introduction levels are too slow for you, you can give the daily puzzles a try. The daily puzzles come with 3 modes:<p>- Standard: a puzzle like the chapter levels, but with all mechanics allowed (excluding linked grids)<p>- Speed: a challenge to see how fast you can solve the puzzle. Only a solution with every star stops the timer. See how you compare to other players that day<p>- Hardcore: the laser device starts out disabled, but other pieces can still be rotated. The positions of the lasers are known, but you don’t know which of the four possible directions they&#x27;re pointing. Only one direction is the correct one and will solve the puzzle with every star. Can you find it?<p>Each chapter takes place in a different world, with its own artwork and music. As you play, you collect runes that will open a portal to the next world, with the goal of returning to your home world.<p>Game development:
The levels are created procedurally with a generator and filtered by a set of rules and conditions, the levels are picked by an agent judge panel and then finally reviewed by me before being put into the game. This was honestly the most challenging part. AI doesn’t understand well what “fun” and “challenging” means to a human, and these concepts are also hard to put into concrete metrics that you can measure. It took a lot of playtesting and iterations to get right.<p>I’m still working on improving the game, so any feedback is appreciated!<p>AI disclosure: the code is written with Claude Code, and I’ve used ChatGPT’s image generator for artwork. The sounds are created on Elevenlabs and the music with Google Flow Music.
