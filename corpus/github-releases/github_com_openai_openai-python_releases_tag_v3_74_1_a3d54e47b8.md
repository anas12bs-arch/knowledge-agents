---
title: "openai/openai-python v3.74.1 released"
url: "https://github.com/openai/openai-python/releases/tag/v3.74.1"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "openai-python"]
date: "2026-12-18T22:16:23Z"
metadata:
  repo: "openai/openai-python"
  version: "v3.74.1"
---

# openai/openai-python v3.74.1 released

> Source: github-releases | Category: changelog | 2026-12-18T22:16:23Z

## openai/openai-python — v3.74.1

## [3.74.1](https://github.com/openai/openai-python/compare/v3.74.0...v3.74.1) (2026-12-18)


### Performance Improvements

* avoid copying growing text while draining Responses streams ([#4495](https://github.com/openai/openai-python/issues/4495)) ([0512170](https://github.com/openai/openai-python/commit/0512170184dd7b40a053c1330949388dbce9fd60))
* avoid copying unused initial WebSocket metadata ([#4501](https://github.com/openai/openai-python/issues/4501)) ([a142b53](https://github.com/openai/openai-python/commit/a142b53ef29695e4023ef15cf723e4445c664660))
* avoid importing NumPy for the first embedding ([#4484](https://github.com/openai/openai-python/issues/4484)) ([6928eb8](https://github.com/openai/openai-python/commit/6928eb862bbf72d956b9912ca0359971cfb4d262))
* consider the combined size of inline images ([#4498](https://github.com/openai/openai-python/issues/4498)) ([644a9c1](https://github.com/openai/openai-python/commit/644a9c12bff29fd8e9ce8815b0fa24c02689eb0a))
* construct concrete response models directly ([#4499](https://github.com/openai/openai-python/issues/4499)) ([7c8ce01](https://github.com/openai/openai-python/commit/7c8ce01751b378d7f7d9524d5ea733b310a65974))
* defer loading aiohttp until client construction ([#4485](https://github.com/openai/openai-python/issues/4485)) ([0c8a01d](https://github.com/openai/openai-python/commit/0c8a01d4039812febd73cf3c01caa03c30149b28))
* defer schemas for untyped response fields ([#4475](https://github.com/openai/openai-python/issues/4475)) ([cf1aa79](https://github.com/openai/openai-python/commit/cf1aa792823525017b9b986026a72ba022e5369e))
* encode large inline media directly to bytes ([#4503](https://github.com/openai/openai-python/issues/4503)) ([367812b](https://github.com/openai/openai-python/commit/367812bc1712a57490e89ae3692519d692d6f912))
* encode large inline media separately from Unicode text ([#4482](https://github.com/openai/openai-python/issues/4482)) ([d6da9b9](https://github.com/openai/openai-python/commit/d6da9b921dbed70b51d23cbe7a64d989d5afe2c1))
* free raw stream events before reading the next event ([#4502](https://github.com/openai/openai-python/issues/4502)) ([6e1c982](https://github.com/openai/openai-python/commit/6e1c9820f13df1824e0606bc8498a15522fe3145))
* keep WebSocket send waiters off the asyncio thread pool ([#4479](https://github.com/openai/openai-python/issues/4479)) ([f1c8f98](https://github.com/openai/openai-python/commit/f1c8f98e068de46bcffe506640c5489f2683af29))
* parse Chat Completion chunks in one pass ([#4478](https://github.com/openai/openai-python/issues/4478)) ([6afa957](https://github.com/openai/openai-python/commit/6afa9575b5ef884757807d3d7427156a532474b0))
* parse large JSON responses directly from bytes ([#4483](https://github.com/openai/openai-python/issues/4483)) ([63a89de](https://github.com/openai/openai-python/commit/63a89de1b6b7d7d926e274f801c52f78bca85fdd))
* release dropped synchronous streams promptly ([#4489](https://github.com/openai/openai-python/issues/4489)) ([3a57f86](https://github.com/openai/openai-python/commit/3a57f86f42cc930a5320e1e7c845327a872823ec))
* release intermediate snapshots when Responses streams finish ([#4488](https://github.com/openai/openai-python/issues/4488)) ([ef66226](https://github.com/openai/openai-python/commit/ef66226d46d6d6668730e09c9f57ff56d956e65b))
* release redundant request state in default SSE streams ([#4480](https://github.com/openai/openai-python/issues/4480)) ([35505ce](https://github.com/openai/openai-python/commit/35505cea4dc00070828ce04ec7d8be9ef21abd1d))
* release upload parts before reading the next chunk ([#4486](https://github.com/openai/openai-python/issues/4486)) ([4883f09](https://github.com/openai/openai-python/commit/4883f0960f18050e12c66e46e09d02fdb1336abf))
* reuse Chat Completion model types across tasks ([#4476](https://github.com/openai/openai-python/issues/4476)) ([7fdef05](https://github.com/openai/openai-python/commit/7fdef05d0efa6cb54186b30a93e6ddc544fb1e0b))
*
