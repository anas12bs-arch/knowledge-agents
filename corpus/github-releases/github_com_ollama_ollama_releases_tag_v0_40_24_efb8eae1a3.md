---
title: "ollama/ollama v0.40.24 released"
url: "https://github.com/ollama/ollama/releases/tag/v0.40.24"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "ollama"]
date: "2026-12-18T07:04:42Z"
metadata:
  repo: "ollama/ollama"
  version: "v0.40.24"
---

# ollama/ollama v0.40.24 released

> Source: github-releases | Category: changelog | 2026-12-18T07:04:42Z

## ollama/ollama — v0.40.24

## MolmoWeb2

Ai2's [molmoweb2](https://ollama.com/library/molmoweb2) is now supported locally in Ollama. It is a family of open browser agents, in 2B, 4B, 9B and 27B sizes, that complete tasks on websites by reading screenshots.

```
ollama pull molmoweb2:9b
```

Note: MolmoWeb2 is a browser agent and runs through Ai2's Chrome extension. Setup steps are on the model page.

## What's Changed

* Clef 2 now runs on Windows and Linux by [@dhiltgen](https://github.com/dhiltgen) in [#20602](https://github.com/ollama/ollama/pull/20602)
* `ollama launch pi` now sets up Pi through the Ollama plugin by [@hoyyeva](https://github.com/hoyyeva) in [#19798](https://github.com/ollama/ollama/pull/19798)
* More reliable tool calling through the OpenAI-compatible API by [@Sampsonyu](https://github.com/Sampsonyu) in [#20564](https://github.com/ollama/ollama/pull/20564) and [@milennalim](https://github.com/milennalim) in [#20587](https://github.com/ollama/ollama/pull/20587)
* Qwen models no longer return an error when a reply contains a malformed tool call and no tools were requested by [@jaingaurav](https://github.com/jaingaurav) in [#20597](https://github.com/ollama/ollama/pull/20597)
* Fixed a crash when loading Qwen4 with a draft model on Apple silicon by [@jaingaurav](https://github.com/jaingaurav) in [#20592](https://github.com/ollama/ollama/pull/20592)
* Better memory tracking on macOS by [@Lanqiao-Luca](https://github.com/Lanqiao-Luca) in [#19897](https://github.com/ollama/ollama/pull/19897)
* Updated dependencies by [@pdevine](https://github.com/pdevine) in [#20635](https://github.com/ollama/ollama/pull/20635)

## New Contributors
* @Sampsonyu made their first contribution in https://github.com/ollama/ollama/pull/20564
* @Lanqiao-Luca made their first contribution in https://github.com/ollama/ollama/pull/19897
* @jayd609 made their first contribution in https://github.com/ollama/ollama/pull/20606

**Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.23...v0.40.24-rc0
