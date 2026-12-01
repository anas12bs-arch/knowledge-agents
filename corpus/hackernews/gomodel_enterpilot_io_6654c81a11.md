---
title: "Show HN: GoModel – an open-source AI gateway – LiteLLM alternative"
url: "https://gomodel.enterpilot.io/"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-01T16:22:33Z"
metadata:
  score: "6"
---

# Show HN: GoModel – an open-source AI gateway – LiteLLM alternative

> Source: hackernews | Category: news | 2026-12-01T16:22:33Z

Score: 6 | Comments: 1

In April 2026 I launched GoModel on HN. GoModel was 4-month-old project those days and nobody used it in prod.  I&#x27;m grateful for the warm and enthusiastic reactions.<p>Today GoModel has 145K+ docker pulls, 45+ contributors. Some companies decided to migrate from LiteLLM or OmniRoute.<p>Wait - what is AI gateway ?
It&#x27;s software for governing AI - you route all your traffic through it, and you can measure every dollar spend, observe every request, set-up budgets, rate limits, or block anything with guardrails. Also, with an AI gateway you can talk to all providers &#x2F; models with one dialect - OpenAI-compatible API or Anthropic-compatible API.<p>What did we ship since April ?
MCP proxy, guardrails, plugin system, messages&#x2F;Anthropic-compatible api, rate limits, LiteLLM migration command, 25+ new providers, early enterprise version, and more.<p>This year:
- LiteLLM was compromised two times
- PortkeyAI stopped maintaining the open-source project after being acquired by Palo Alto Networks
- TensorZero stopped operating and return the money to investors<p>I believe that there is still a huge need for a fast, reliable, AI gateway on the market. Also, I believe that GoModel is the fastest AI gateway on the market with a reasonable set of features as of today. I run an open-source self-reproducible benchmark. Some people ask about it during my first Show HN post (link below).<p>In comparison to LiteLLM:<p>- 17x smaller docker image (23 MB vs 396 MB)<p>- 26x lower p50 latency (gateway overhead)<p>- consumes 23x less memory<p>There is still long way ahead, today I&#x27;d like to ask - what&#x27;s stopping you from giving a chance to it in prod? I&#x27;d appreciate any feedback<p>Links:<p>GitHub: <a href="https:&#x2F;&#x2F;github.com&#x2F;ENTERPILOT&#x2F;GoModel&#x2F;" rel="nofollow">https:&#x2F;&#x2F;github.com&#x2F;ENTERPILOT&#x2F;GoModel&#x2F;</a><p>April thread: <a href="https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=47849097">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=47849097</a><p>Benchmark: <a href="https:&#x2F;&#x2F;github.com&#x2F;ENTERPILOT&#x2F;ai-gateway-reproducible-benchmark" rel="nofollow">https:&#x2F;&#x2F;github.com&#x2F;ENTERPILOT&#x2F;ai-gateway-reproducible-benchm...</a>
