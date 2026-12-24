---
title: "Show HN: Wikimile: Pokémon Go for Wikipedia"
url: "https://wikimile.com/"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-24T18:16:31Z"
metadata:
  score: "9"
---

# Show HN: Wikimile: Pokémon Go for Wikipedia

> Source: hackernews | Category: news | 2026-12-24T18:16:31Z

Score: 9 | Comments: 3

Hey HN! I&#x27;ve been working for the past 2 months on Wikimile. It takes  Wikipedia articles that have coordinates and turns them into secret cards on a map. To get a card you have to actually walk to the place!<p>It started in Tokyo: I kept walking around and realizing later that I&#x27;d passed places with great stories without knowing. It&#x27;s been really fun to work on, and I&#x27;m learning a bit more about Taipei (where I live now). One guy collected 32 cards while visiting Tokyo. He told me he loved it because it let him see the unusual parts of the city more than the mainstream stuffs, and sometimes there&#x27;s a fun card with a fact you wouldn&#x27;t expect.<p>Built with MapLibre + Protomaps (thanks brandon!) and using it in many place in the app (including the packet ;) ) . Spent a good amount of time on the onboarding: if you have an iPhone, check out <a href="https:&#x2F;&#x2F;wikimile.com&#x2F;i&#x2F;eric" rel="nofollow">https:&#x2F;&#x2F;wikimile.com&#x2F;i&#x2F;eric</a>. It uses an iOS App Clip, so you open your first card before downloading anything ( App Clips are underrated )! Android is an APK for now, Google Play is still reviewing it (I have google play testing if you prefer, just get into the waitlist).<p>Now the fun part I did to get users: The iOS version got released the same week I was heading to Phuket for the EDC music festival.  Figured people traveling there could be my first users, so I added a hidden festival mode that uses the same card and steps mechanism, but with the artists performing at the festival. I built a better map of the festival and threw in some hidden side quests.<p>I think I was doing something completely unimaginable last year: since you catch an artist within 50m of their stages, locations of them had to be accurate, and the festival changes its layout every year. I asked Claude to check satellite images and the previous years&#x27; plans to map it as accurately as possible. Then I made sure the map and the locations of everything could be updated server side, so I could ask Claude to fix things while I was at the festival. ended up with 535 ravers using it over the weekend! They danced 6.44 million steps,  caught 1,400+ artist cards across 122 of the 129 sets! One guy caught 42 of the 43 sets on Sunday, he just spent the festival running between stages.<p>I&#x27;m not entirely sure where it&#x27;s going, and I&#x27;m thinking about splitting the app in two. Would love your feedbacks!<p>I&#x27;m at eric@wikimile.com
